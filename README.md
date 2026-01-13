# DaVinci Resolve Macros Collection

A collection of useful macros for DaVinci Resolve that enhance video editing workflows with highlighting and annotation tools.

## Overview

This repository contains custom Fusion macros designed to streamline common video editing tasks in DaVinci Resolve. These macros provide easy-to-use highlighting and annotation tools that can be applied directly to clips or adjustment layers.

## Macros

### Highlighter Collection

Located in the `highlighter/` directory, this collection provides tools for creating visual highlights and annotations on video content.

#### HighlightOutline.setting

A versatile highlighting macro that creates customizable outline overlays with the following features:

- **Shape Options**: Rectangle or Ellipse shapes
- **Stroke Controls**: Adjustable color, opacity, width, and feathering
- **Fill Options**: Optional fill with customizable color and opacity  
- **Shadow Effects**: Optional drop shadow with blur and opacity controls
- **Interactive Controls**: On-screen gizmos for easy positioning and sizing

#### CalloutOutlineLabel.setting

An advanced callout macro that combines highlighting with text labels and leader lines:

- **All HighlightOutline features** plus:
- **Text Labels**: Customizable text with font size and color controls
- **Label Box**: Background box for text with adjustable corner radius and opacity
- **Leader Lines**: Connecting lines between highlight and label with customizable width and color
- **Global Fade**: Master opacity control for the entire effect

## Installation

### As Fusion Macros (Recommended)

Copy the `.setting` files to your DaVinci Resolve Fusion Macros directory:

- **Windows**: `%AppData%/Blackmagic Design/DaVinci Resolve/Support/Fusion/Macros`
- **macOS**: `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Macros`  
- **Linux**: `~/.local/share/BlackmagicDesign/DaVinciResolve/Fusion/Macros`

### As Edit Effects

Alternatively, install as Edit page effects:

- **Windows**: `%AppData%/Blackmagic Design/DaVinci Resolve/Support/Fusion/Templates/Edit/Effects`
- **macOS**: `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Templates/Edit/Effects`
- **Linux**: `~/.local/share/BlackmagicDesign/DaVinciResolve/Fusion/Templates/Edit/Effects`

## Usage

### Edit Page

1. Drag the macro onto a clip or Adjustment Clip
2. Adjust parameters in the Inspector panel
3. Use on-screen controls for positioning (when enabled)

### Fusion Page  

1. Add via **Add Tool > Macro** menu
2. Connect to your media input
3. Adjust parameters in the tool properties

## Requirements

- DaVinci Resolve 16.0 or later
- Compatible with DaVinci Resolve Studio and free versions

## Contributing

Contributions are welcome! Please feel free to submit pull requests with new macros, improvements, or bug fixes.

## License

This project is licensed under the BSD 3-Clause License - see the [LICENSE](LICENSE) file for details.
