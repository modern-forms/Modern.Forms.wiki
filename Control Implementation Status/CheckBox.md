Tracks parity with System.Windows.Forms.CheckBox.

**Legend**
- **Checked**: Implemented (optional description pointing elsewhere if moved or renamed)
- **Unchecked**: To be implemented
- **Strikethrough**: Do not plan on implementing

## Constructors
- [x] CheckBox ()

## Properties
- [x] ~~Appearance~~
  - Low usefulness
- [x] AutoCheck
- [x] AutoEllipsis
- [x] ~~AutoSize~~
  - No need to override
- [x] BackColor
  - Moved to `Button.Style.BackgroundColor`
- [x] CheckAlign
  - Moved to `GlyphAlign`
- [x] Checked
- [x] CheckState
- [ ] Command
- [ ] CommandParameter
- [x] ~~CreateParams~~
  - Controls do not use native control params
- [ ] DefaultImeMode
- [x] DefaultSize
- [x] ~~FlatAppearance~~
- [x] ~~FlatStyle~~
- [x] Image
- [x] ImageAlign
- [x] ImageIndex
- [x] ImageKey
- [x] ImageList
- [x] ~~IsDefault~~
  - CheckBox shouldn't be a default button
- [x] ~~Text~~
  - No need to override
- [x] TextAlign
- [x] TextImageRelation
- [x] ThreeState
- [x] ~~UseCompatibleTextRendering~~
- [ ] UseMnemonic
- [x] ~~UseVisualStyleBackColor~~

## Methods
- [ ] CreateAccessibilityInstance ()
- [x] ~~Dispose (bool)~~
  - No need to override
- [ ] GetPreferredSize (Size)
- [x] ~~OnAppearanceChanged (EventArgs)~~
  - Low usefulness
- [x] OnCheckedChanged (EventArgs)
- [x] OnCheckStateChanged (EventArgs)
- [x] OnClick (EventArgs)
- [ ] OnCommandCanExecuteChanged (EventArgs)
- [ ] OnCommandChanged (EventArgs)
- [ ] OnCommandParameterChanged (EventArgs)
- [x] ~~OnEnabledChanged (EventArgs)~~
  - No need to override
- [x] ~~OnGotFocus (EventArgs)~~
  - No need to override
- [x] ~~OnHandleCreated (EventArgs)~~
  - No need to override
- [x] ~~OnKeyDown (KeyEventArgs)~~
  - No need to override
- [x] OnKeyUp (KeyEventArgs)
- [x] ~~OnLostFocus (EventArgs)~~
  - No need to override
- [x] ~~OnMouseDown (MouseEventArgs)~~
  - No need to override
- [x] ~~OnMouseEnter (EventArgs)~~
  - No need to override
- [x] ~~OnMouseLeave (EventArgs)~~
  - No need to override
- [x] ~~OnMouseMove (MouseEventArgs)~~
  - No need to override
- [x] ~~OnMouseUp (MouseEventArgs)~~
  - No need to override
- [x] OnPaint (PaintEventArgs)
- [x] ~~OnParentChanged (EventArgs)~~
  - No need to override
- [ ] OnRequestCommandExecute (EventArgs)
- [x] ~~OnTextChanged (EventArgs)~~
  - No need to override
- [x] ~~OnVisibleChanged (EventArgs)~~
  - No need to override
- [ ] ProcessMnemonic (char)
- [x] ~~RescaleConstantsForDpi (int, int)~~
  - Shouldn't be needed
- [x] ~~ResetFlagsandPaint ()~~
  - Shouldn't be needed
- [x] ToString ()
- [x] ~~WndProc (Message&)~~
  - Controls do not use native OS messages

## Events
- [x] ~~AppearanceChanged~~
  - Low usefulness
- [x] ~~AutoSizeChanged~~
  - No need to override
- [x] CheckedChanged
- [x] CheckStateChanged
- [ ] CommandCanExecuteChanged
- [ ] CommandChanged
- [ ] CommandParameterChanged

