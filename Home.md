Welcome to the RTX-Remix-Community-Edition wiki!

## Community Fork Contributions

This community edition incorporates several key contributions from other forks:

### CR's XeSS 2 Implementation
**Repository:** https://github.com/sambow23/dxvk-remix-gmod/tree/xess2-prod  
**Features:**
- Intel XeSS 2.1 upscaling integration
- Improved XeSS mip bias calculation for better texture sampling
- Enhanced performance for Intel Arc GPUs and compatible hardware
- Additional XeSS configuration options and controls

### Xoxor's ImGUI Themes
**Repository:** https://github.com/xoxor4d/dxvk-remix/tree/pr/imgui_theme  
**Features:**
- Custom ImGUI theming system for the RTX Remix interface
- Enhanced visual styling for development and debugging tools
- Improved user interface aesthetics and customization options
- Better color schemes and layout improvements for the debug interface

### CR's Legacy Emissive Texture Category
**Repository:** https://github.com/sambow23/dxvk-remix-gmod/tree/le-prod  
**Features:**
- Advanced legacy emissive texture handling system
- Per-texture emissive intensity control with hash-based configuration
- Per-texture emissive color tint support (RGB values)
- Alpha channel inversion options for legacy emissive textures
- Improved categorization system for legacy materials
- Enhanced ImGUI controls for emissive texture management
- Support for legacy material property overrides and customization

### CR's AGX Tonemapper
**Repository:** https://github.com/sambow23/dxvk-remix-gmod/tree/agx-prod  
**Features:**
- AgX tonemapping implementation as an alternative to ACES
- Comprehensive AgX parameter controls (gamma, saturation, exposure offset)
- Multiple AgX look options: None, Punchy, Golden, Greyscale
- Advanced AgX controls: contrast, slope, and power adjustments
- Integration with both global and local tonemapping modes
- Support for AgX in HDR processing pipeline
- Enhanced color grading capabilities with AgX-specific transforms

### Implementation Details

These contributions have been integrated to provide:
- **Enhanced Upscaling**: XeSS 2.1 support for improved performance on Intel hardware
- **Better User Experience**: Improved ImGUI theming and interface design
- **Advanced Material Control**: Sophisticated legacy emissive texture management
- **Superior Image Quality**: AgX tonemapping for more cinematic and artistic rendering

All features maintain compatibility with existing RTX Remix configurations while providing additional options for advanced users and developers.
