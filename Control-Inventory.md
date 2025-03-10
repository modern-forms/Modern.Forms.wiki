List of [Windows Forms controls](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/controls-to-use-on-windows-forms) and their Modern.Forms equivalents.

## Controls

### Implemented

These controls have implementations that are considered usable. Feel free to file issues for bugs or missing features in these controls.

| Windows Forms | Modern.Forms |
| - | - |
| [Button](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/button-control-windows-forms) | [Button](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/Button.cs) |
| [CheckBox](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/checkbox-control-windows-forms) | [CheckBox](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/CheckBox.cs) |
| [ComboBox](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/combobox-control-windows-forms) | [ComboBox](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/ComboBox.cs) |
| [ContextMenuStrip](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/contextmenustrip-control) | [ContextMenu](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/ContextMenu.cs) |
| [FlowLayoutPanel](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/flowlayoutpanel-control-windows-forms) | [FlowLayoutPanel](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/FlowLayoutPanel.cs)
| [HScrollBar](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/hscrollbar-and-vscrollbar-controls-windows-forms) | [HorizontalScrollBar](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/HorizontalScrollBar.cs) |
| [Label](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/label-control-windows-forms) | [Label](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/Label.cs) |
| [ListBox](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/listbox-control-windows-forms) | [ListBox](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/ListBox.cs) |
| [MenuStrip](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/menustrip-control-windows-forms) | [Menu](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/Menu.cs)
| [Panel](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/panel-control-windows-forms) | [Panel](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/Panel.cs) |
| [PictureBox](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/picturebox-control-windows-forms) | [PictureBox](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/PictureBox.cs) |
| [ProgressBar](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/progressbar-control-windows-forms) | [ProgressBar](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/ProgressBar.cs) |
| [RadioButton](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/radiobutton-control-windows-forms) | [RadioButton](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/RadioButton.cs) |
| [SplitContainer](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/splitcontainer-control-windows-forms) | [SplitContainer](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/SplitContainer.cs) |
| [StatusStrip](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/statusstrip-control) | [StatusBar](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/StatusBar.cs) |
| [TabControl](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/tabcontrol-control-windows-forms) | [TabControl](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/TabControl.cs) |
| [TableLayoutPanel](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/tablelayoutpanel-control-windows-forms) | [TableLayoutPanel](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/TableLayoutPanel.cs) |
| [TextBox](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/textbox-control-windows-forms) | [TextBox](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/TextBox.cs) |
| [ToolStrip](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/toolstrip-control-windows-forms) | [ToolBar](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/ToolBar.cs) |
| [TreeView](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/treeview-control-windows-forms) | [TreeView](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/TreeView.cs) |
| [VScrollBar](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/hscrollbar-and-vscrollbar-controls-windows-forms) | [VerticalScrollBar](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/VerticalScrollBar.cs) |

### Not Implemented

These controls have not been implemented and are tracked here. Please do not file issues about them.

| Windows Forms | Modern.Forms |
| - | - |
| [BindingNavigator](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/bindingnavigator-control-windows-forms) | Not implemented |
| [CheckedListBox](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/checkedlistbox-control-windows-forms) | Not implemented, will likely support check boxes in [ListBox](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/ListBox.cs) |
| [DataGridView](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/datagridview-control-windows-forms) | Not implemented |
| [DateTimePicker](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/datetimepicker-control-windows-forms) | Not implemented |
| [DomainUpDown](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/domainupdown-control-windows-forms) | Not implemented |
| [GroupBox](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/groupbox-control-windows-forms) | Not implemented |
| [LinkLabel](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/linklabel-control-windows-forms) | Not implemented |
| [ListView](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/listview-control-windows-forms) | There is a barely functional [ListView](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/ListView.cs), however it is not considered usable. |
| [MaskedTextBox](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/maskedtextbox-control-windows-forms) | Not implemented |
| [MonthCalendar](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/monthcalendar-control-windows-forms) | Not implemented |
| [NumericUpDown](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/numericupdown-control-windows-forms) | Not implemented |
| [PrintPreviewControl](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/printpreviewcontrol-control-windows-forms) | Not implemented |
| [RichTextBox](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/richtextbox-control-windows-forms) | Not implemented |
| [ToolStripContainer](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/toolstripcontainer-control) | Not implemented |
| [ToolStripPanel](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/toolstrippanel-control) | Not implemented |
| [ToolStripProgressBar](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/toolstripprogressbar-control-overview) | Not implemented |
| [ToolStripStatusLabel](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/toolstripstatuslabel-control) | Not implemented |
| [TrackBar](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/trackbar-control-windows-forms) | Not implemented |
| [WebBrowser](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/webbrowser-control-windows-forms) | Not implemented |

### Obsoleted

These controls were obsoleted in Winforms, and we will likely not be implementing them.

| Windows Forms | Modern.Forms |
| - | - |
| [~~DataGrid~~](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/datagrid-control-windows-forms) | Obsoleted by DataGridView control |
| [~~Splitter~~](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/splitter-control-windows-forms) | Obsoleted by SplitContainer control |
| [~~StatusBar~~](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/statusbar-control-windows-forms) | Obsoleted by StatusStrip control |
| [~~ToolBar~~](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/toolbar-control-windows-forms) | Obsoleted by ToolStrip control |

## Components

### Implemented

These components have implementations that are considered usable. Feel free to file issues for bugs or missing features in these components .

| Windows Forms | Modern.Forms |
| - | - |
| [FolderBrowserDialog](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/folderbrowserdialog-component-windows-forms) | [FolderBrowserDialog](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/FolderBrowserDialog.cs) |
| [ImageList](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/imagelist-component-windows-forms) | [ImageList](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/ImageList.cs)|
| [OpenFileDialog](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/openfiledialog-component-windows-forms) | [OpenFileDialog](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/OpenFileDialog.cs) |
| [SaveFileDialog](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/savefiledialog-component-windows-forms) | [SaveFileDialog](https://github.com/modern-forms/Modern.Forms/blob/main/src/Modern.Forms/SaveFileDialog.cs) |

### Not Implemented

These components have not been implemented and are tracked here. Please do not file issues about them.

| Windows Forms | Modern.Forms |
| - | - |
| [ColorDialog](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/colordialog-component-windows-forms) | Not implemented |
| [ErrorProvider](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/errorprovider-component-windows-forms) | Not implemented |
| [FontDialog](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/fontdialog-component-windows-forms) | Not implemented |
| [HelpProvider](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/helpprovider-component-windows-forms) | Not implemented |
| [NotifyIcon](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/notifyicon-component-windows-forms) | Not implemented |
| [PageSetupDialog](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/pagesetupdialog-component-windows-forms) | Not implemented |
| [PrintDialog](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/printdialog-component-windows-forms) | Not implemented |
| [PrintDocument](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/printdocument-component-windows-forms) | Not implemented |
| [PrintPreviewDialog](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/printpreviewdialog-control-windows-forms) | Not implemented |
| [Timer](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/timer-component-windows-forms) | Not implemented |
| [ToolTip](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/tooltip-component-windows-forms) | Not implemented |

### Obsoleted

These components were obsoleted in Winforms, and we will likely not be implementing them.

| Windows Forms | Modern.Forms |
| - | - |
| [~~BackgroundWorker~~](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/backgroundworker-component) | Likely superseded by newer patterns like async/await |
| [~~ContextMenu~~](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/contextmenu-component-windows-forms) | Obsoleted by ContextMenuStrip control |
| [~~MainMenu~~](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/controls/mainmenu-component-windows-forms) | Obsoleted by MainMenuStrip control |





