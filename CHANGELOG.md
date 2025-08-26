# Changelog

## [1.2.3] - 2024-01-26

### Fixed
- **Safari Poster Frames**: MOV/MP4 files now show poster frames in Safari
  - Safari with non-HLS content now uses `preload="auto"` to generate thumbnails
  - HLS content continues using `preload="metadata"` as before
  - Ensures consistent poster frame behavior across all video types

## [1.2.2] - 2024-01-26

### Changed
- **Safari Strategy**: Safari now uses native player for ALL content types (not just HLS)
  - Provides consistent user experience within Safari
  - Better performance and battery life
  - Full support for Safari-specific features (AirPlay, etc.)
- **Simplified Detection**: Consolidated Safari detection into dedicated `isSafari()` method
- **Documentation**: Updated README to explain Safari's native-only approach

### Technical Rationale
Using Safari's native player for all content provides consistency and reliability. Since Safari's native HLS cannot be overridden by Video.js anyway, and the main benefits of our custom player (IPFS HLS support, quality selection) are already handled by Safari natively, this approach simplifies the codebase while improving user experience.

## [1.2.1] - 2024-01-26

### Changed
- **Safari Detection**: Moved from indirect capability correlation to explicit Safari detection
  - Now uses WebKit-specific properties to identify Safari browsers
  - More reliable detection using multiple fallback methods
  - Distinguishes Safari from Chrome (which also has some WebKit properties)
- **Documentation**: Updated README to be transparent about browser-specific workarounds
  - Philosophy section now acknowledges Safari-specific handling
  - Browser compatibility notes explicitly mention Safari detection
  - Clarified that this is a Video.js 8.x limitation, not a player design choice

### Technical Details
- Detection uses `webkitEnterFullscreen`, `webkitSupportsFullscreen`, and `window.safari`
- Scalable pattern allows easy addition of other browser-specific workarounds if needed
- Debug mode logs Safari detection details for troubleshooting

## [1.2.0] - 2024-01-25

### Added
- **Seamless Loading Experience**: No flash or layout shift during video initialization
  - Preemptive CSS sizing establishes 16:9 aspect ratio immediately
  - Loading spinner shows during enhancement
  - Smooth fade-in transition when ready
- **Safari HLS Support**: Automatic fallback to native player for HLS content in Safari
- **Loading State System**: Three states (loading, ready, error) for professional UX
- **Enhanced Documentation**: 
  - "All-in-One Solution" positioning
  - Loading states documentation
  - CSS requirements guide

### Changed
- **Safari Documentation**: Corrected to reflect that HLS works via native player
- **Console Logging**: All console statements now respect debug mode
- **CSS Optimization**: Removed redundant rules and improved organization
- **README Enhancement**: Complete overhaul emphasizing all-in-one capabilities

### Fixed
- Initial flash of unstyled/small video elements
- Safari HLS playback issues (now uses native player automatically)
- Version number consistency between package.json and source code
- Modal video sizing with native players

### Technical Details
- Native player detection via capability checks (not browser sniffing)
- Magic byte detection for extensionless IPFS CIDs
- Automatic player strategy selection based on capabilities
- Pure CSS-based loading states (no JavaScript delays)

## Previous Versions
- v1.1.4 and earlier: Initial releases with basic IPFS HLS support