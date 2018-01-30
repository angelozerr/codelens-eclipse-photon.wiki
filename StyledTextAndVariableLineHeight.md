# StyledText Performance

The `StyledText` is `fast with large content when line height is fixed`. For instance if you open the StyledText.java (around 10500 lignes) in the JDT Java Editor, there is none freeze:

 * on the load of the editor.
 * when user change content.
 
JDT Java Editor by default uses fixed line height. But when you set the StyledText in the `variable line height` mode (ex: you activate word wrap with `Toggle Word Wrap`), performance are very bad, there are every time freeze:

 * on the load of the editor.
 * when user change content.

The main reason is about compute of lines height which is done every time:

 * to `compute size of vertical scroll bar`
 * call of `JFaceTextUtils#computeLineHeight(StyledText textWidget, int startLine, int endLine, int lineCount)` in several part of code like `OverviewRuler`, `LineNumberRulerColumn`, etc
 
## What is a variable line height?

The variable line height means that each lines can have a given line height. This mode is activate when:

 * `StyledText#setWordWrap(true)` is called.
 * `StyledText#setLineSpacing(int lineSpacing)` is called.
 * `StyledText#setLineSpacingProvider(StyledTextLineSpacingProvider lineSpacingProvider)` is called.
 * private method `StyledText#setStyleRanges(int start, int length, int[] ranges, StyleRange[] styles, boolean reset)` is called and on of styles returns true for `StyleRange#isVariableHeight` (when style range defines a font, a metrics or a rise) :
 
```java
boolean isVariableHeight() {
	return font != null || metrics != null || rise != 0;
}
```
 
## Why compute of variable line height is slow?

To understand why compute of fixed line height is quick and compute of variable line height is slow, I suggest you to see the `StyledText#getLinePixel(int lineIndex)` code.

 * for fixed line height, it uses the fixed value line height `renderer.getLineHeight()` (ex: 20 for Windows): 

```java
public int getLinePixel(int lineIndex) {
	checkWidget();
	int lineCount = content.getLineCount();
	lineIndex = Math.max(0, Math.min(lineCount, lineIndex));
	if (isFixedLineHeight()) {
		int lineHeight = renderer.getLineHeight();
		return lineIndex * lineHeight - getVerticalScrollOffset() + topMargin;
	}
	...
}
```

 * for variable line height, it loops for each lines and compute the line height of each lines with `renderer.getLineHeight(int lineIndex)`

```java
public int getLinePixel(int lineIndex) {
	checkWidget();
	int lineCount = content.getLineCount();
	...
	if (lineIndex == topIndex) return topIndexY + topMargin;
	int height = topIndexY;
	if (lineIndex > topIndex) {
		for (int i = topIndex; i < lineIndex; i++) {
			height += renderer.getLineHeight(i);
		}
	} else {
		for (int i = topIndex - 1; i >= lineIndex; i--) {
			height -= renderer.getLineHeight(i);
		}
	}
	return height + topMargin;
}
```

The code of `StyledTextRenderer#getLineHeight(int lineIndex)` searchs in the lineHeight cache if line height was computed and otherwise call `StyledTextRenderer#calculate(int startLine, int lineCount)`. The call of this method uses `TextLayout#getBounds()` which is fast for a few lines but not for a lot of lines.

## StyledTextRenderer & lineHeight/lineWidth cache

StyledTextRenderer caches the line height and width of each lines in two int arrays lineHeight/lineWidth. This cache is updated when `StyledTextRenderer#calculate(int startLine, int lineCount)` is called and rested with -1 value when:

 * line content changed (see `StyledTextRenderer#textChanging`)
 * `StyledTextRenderer#reset(int startLine, int lineCount)` is called. This method is called every time:
   * when font changed (see StyledText#setFont)
   * when styles applied changed (see StyledText#setStyleRanges)
   * etc
   
When line height/width is different from -1 (not reseted) and `StyledTextRenderer#calculate(int startLine, int lineCount)` is called, it doesn't recompute the values with TextLayout and performance are good. For instance as soon as you type character in the StyledText, `StyledTextRenderer#calculateClientArea` is called and recompute the full visible lines with `StyledTextRenderer#calculate(int startLine, int lineCount)`.

The compute of lineWidth is only used to get the max of line width to manage horizontal scroll bar. In fixed line height mode, the max lineWidth is updated only when line is visible (when calculateClientArea is called). In other words we don't need to compute the whole lineWidth.

## CodeMining Performance problem with JDT

CodeMining uses `StyledText#setLineSpacingProvider(StyledTextLineSpacingProvider lineSpacingProvider)` to draw CodeMining in the line spacing (LineHeaderAnnotation). 
CodeMining will uses too GlyphMetrics to draw annotation in the line content  (LineContentAnnotation).

CodeMining feature is unusable with large file content, that's why I would like to improve StyledText with variable line height:

 * on the load of the editor. Today the load of the editor freezes because the full line height must be recomputed.
 * when user change content. As soon as you change some content in the JDT Java editor, a big range of lineHeight is reseted because of StyleRanges. The lineHeight  ranges must be recomputed every time and freezes the editor. 

## Ideas to improve performance of variable line height with line spacing

Performance must be improved with variable line height:

 * on the load of the editor. To improve the load, we must not call the `StyledTextRenderer#calculate(int startLine, int lineCount)` for the all lines. `StyledTextRenderer#calculate(int startLine, int lineCount)` must be called only for visible lines (like in fixed line height mode). This improvement concerns only line spacing.
 The idea of this improvement is to compute line height with line spacing to avoid calling calculate() and it must follow this case: 
   * word wrap is not activated
   * there is no style which could change the line height. 

See https://bugs.eclipse.org/bugs/show_bug.cgi?id=530019
 
 * when user change content. When styles range are applied, we must invalidate the line height / width only if need (when Font changed, GlyphMetrics changed or rise changed). 
 
See https://bugs.eclipse.org/bugs/show_bug.cgi?id=530019 Please note that this bug will improve word wrap when user will type something. But of you do Ctrl+Z, the `StyledTextrenderer#reset()` is called and invalidate cache and freeze are again.

See https://bugs.eclipse.org/bugs/show_bug.cgi?id=529570

## Step for gerrit patch

As it's a big changed and it doesn't exists JUnit tests for that, I have created new JUnit tests. If you are OK, I think we should cut the gerrit patch in several patches

### Step 1

Add JUnit Test with applied of styles (font, GlyphMetrics) and check the line height. 
 
### Step 2

Modify in StyledTextRenderer, the 2 int array lineWidth, lineHeight with one array of LineSizeInfo class which contains the width and height. JUnit should continue to work. LineSizeInfo class will host in the step3 other information like current max font, rise and glyphmetrics. 

### Step 3

Reset line height/width when styles applied only if need (when font changed, GlyphMetrics or rise changed). See https://bugs.eclipse.org/bugs/show_bug.cgi?id=530019

### Step4

Compute the line height by using line spacing if possible in `StyledTextRenderer#getLineHeight(int lineIndex)`:

Code will looks like:

```java
int getLineHeight(int lineIndex) {
	LineSizeInfo line = lineSizes[lineIndex];
	if (line == null || line.height == -1) {
		if (styledText.wordWrap || styledText.visualWrap || (line != null && line.hasStyleForVariableHeight())) {
		   // Word wrap activated or style of lines will modify the line height
		   // Use TextLayout
			calculate(lineIndex, 1);
		} else if (styledText.lineSpacing > 0) {
			// line spacing case.
			lineSizes[lineIndex].height =  getLineHeight() + styledText.lineSpacing;
		}
		else if (lineSpacingProvider != null) {
			// line spacing provider case.
			Integer lineSpacing = lineSpacingProvider.getLineSpacing(lineIndex);
			lineSizes[lineIndex].height = getLineHeight() + (lineSpacing != null ? lineSpacing : 0);
		} else {
			/* wrap, custom StyleRange with Font, GlyphMetrics cases
			 */
			calculate(lineIndex, 1);
		}
	}
	return lineSizes[lineIndex].height;
}
```

And in StyledText#resetCache, call of calulateIdle must not be done if we are not in word wrap or there is styles which doesn't invalidate the cache

```java
void resetCache(int firstLine, int count,  boolean resetLineSize) {
	int maxLineIndex = renderer.maxWidthLineIndex;
	boolean hasStyleForVariableHeight = renderer.reset(firstLine, count, resetLineSize);
	if (!hasStyleForVariableHeight) return;

	renderer.calculateClientArea();
	if (0 <= maxLineIndex && maxLineIndex < content.getLineCount()) {
		renderer.calculate(maxLineIndex, 1);
	}
	setScrollBars(true);
	if (!isFixedLineHeight()) {

		if (topIndex > firstLine) {
			verticalScrollOffset = -1;
		}
		if ((wordWrap || visualWrap || ))
		renderer.calculateIdle();
	}
}
```
See https://bugs.eclipse.org/bugs/show_bug.cgi?id=529570

Please give me your comments, Thanks!