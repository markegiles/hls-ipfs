# Universal IPFS Video Player - DASH Update Plan

## Executive Summary

This document outlines the evolution of IPFS HLS Player into a **Universal IPFS Video Player** that seamlessly handles both HLS (legacy platform content) and DASH (new platform content) without requiring content migration. The player will be a single, all-in-one solution that works for all users regardless of which streaming format the content uses.

### The Universal Player Vision

**One player, all formats, zero migration:**
- **HLS Support**: Maintained for all existing legacy platform content
- **DASH Support**: Added for new platform capabilities and future content
- **Automatic Detection**: Player determines format and uses appropriate engine
- **Transparent to Users**: Same API, same experience, regardless of underlying format

### Why Add DASH?

- **New Platform Requirements**: Modern codecs (AV1), multiple audio tracks, advanced DRM
- **Full Player Control**: Complete control over playback on all devices (like Netflix/YouTube)
- **Future-Proof**: ISO standard that evolves with industry needs
- **Better Performance**: Superior ABR algorithms and bandwidth efficiency
- **No Content Migration**: Existing HLS content continues working perfectly

### Timeline Estimate

- **Phase 0** (1 week): Repository standardization from ipfs-hls-player to ipfs-player
- **Phase 1** (2-3 months): Add DASH engine alongside HLS engine
- **Phase 2** (3-4 months): Unified API with automatic format detection
- **Phase 3** (4-6 months): Advanced features leveraging DASH capabilities

## Platform Architecture

### Legacy Platform (HLS)
```
Use Cases:
✅ Existing content library
✅ Simple streaming needs
✅ Backwards compatibility
✅ Smaller file requirements

Continues to serve:
• All current IPFS video content
• Basic streaming applications
• Low-complexity deployments
```

### New Platform (DASH)
```
Use Cases:
✅ Next-gen codec support (AV1, VP9)
✅ Multi-language/multi-track content
✅ Advanced DRM requirements
✅ Professional streaming features

Enables:
• Cinema-quality streaming
• Interactive video experiences
• Advanced analytics and QoE
• Future codec adoption
```

### Universal Player Handles Both
```
Automatic Detection:
• .m3u8 / #EXTM3U → HLS Engine
• .mpd / <?xml MPD → DASH Engine
• Magic byte detection for CIDs
• Seamless engine switching
```

## Implementation Strategy

### Phase 0: Repository Standardization (Week 1)

**Goal**: Rename project from `ipfs-hls-player` to `ipfs-player` to reflect universal video support

#### Safari Strategy Evolution

**Current (v1.x - HLS only)**:
- Safari uses native player for ALL content types
- Provides consistency within Safari ecosystem
- Simpler codebase since Video.js can't override Safari HLS anyway

**Future (v2.x - with DASH)**:
- Safari uses native player ONLY for HLS (Video.js limitation)
- Safari uses Video.js for DASH, MP4, MOV, WebM
- Rationale: Since DASH requires Video.js anyway, use it for all customizable formats
- Creates consistency between all formats that CAN use custom controls

```javascript
// v1.x Strategy (current)
if (this.isSafari()) {
  return 'native';  // All content uses native
}

// v2.x Strategy (with DASH)
if (this.isSafari()) {
  if (this.isHLSContent(src, type)) {
    return 'native';  // Only HLS uses native (no choice)
  }
  return 'videojs';   // Everything else uses Video.js
}
```

This evolution makes sense because:
1. DASH requires Video.js on Safari (no native support)
2. Once users see custom controls for DASH, consistency favors using them for MP4/MOV too
3. Only HLS remains native due to Video.js 8.x limitations
4. As DASH becomes primary, most content will have full feature parity

#### Why Standardize?
- The player will support both HLS (legacy) and DASH (new platform)
- Current name `ipfs-hls-player` is misleading once DASH is added
- `ipfs-player` accurately represents a universal IPFS video player
- Better positioning for future format support (WebM, AV1, etc.)

#### Standardization Changes

##### 1. File and Directory Renaming
```
src/ipfs-hls-player.js      → src/ipfs-player.js
css/ipfs-hls-player.css     → css/ipfs-player.css
dist/ipfs-hls-player.js     → dist/ipfs-player.js
dist/ipfs-hls-player.min.js → dist/ipfs-player.min.js
dist/ipfs-hls-player.esm.js → dist/ipfs-player.esm.js
```

##### 2. Code Updates
```javascript
// Class and API names
class IPFSHLSPlayer → class IPFSPlayer
window.IPFSHLSPlayer → window.IPFSPlayer
window.IPFSHLSPlayerBundle → window.IPFSPlayerBundle
window.ipfsHLSPlayerConfig → window.ipfsPlayerConfig

// Console messages
"IPFSHLSPlayer:" → "IPFSPlayer:"

// CSS classes
.ipfs-hls-player → .ipfs-player
.ipfs-native-player (keep as-is)
.ipfs-video-container (keep as-is)
```

##### 3. Package Configuration
```json
// package.json
{
  "name": "ipfs-player",  // was ipfs-hls-player
  "description": "Universal video player optimized for IPFS content",
  "main": "dist/ipfs-player.js",
  "module": "dist/ipfs-player.esm.js",
  "unpkg": "dist/ipfs-player.min.js"
}
```

##### 4. Webpack Configuration
```javascript
// webpack.config.js
entry: './src/ipfs-player.js',  // was ipfs-hls-player.js
output: {
  filename: 'ipfs-player.js',   // was ipfs-hls-player.js
  library: 'IPFSPlayerBundle'   // was IPFSHLSPlayerBundle
}
```

##### 5. Backwards Compatibility
```javascript
// In src/ipfs-player.js - provide aliases for compatibility
window.IPFSHLSPlayer = window.IPFSPlayer;  // Deprecated alias
window.ipfsHLSPlayerConfig = window.ipfsPlayerConfig;  // Config alias

console.warn('IPFSHLSPlayer is deprecated. Please use IPFSPlayer instead.');
```

#### Migration Guide for Users

##### Before (v1.x):
```html
<link rel="stylesheet" href="ipfs-hls-player.css">
<script src="ipfs-hls-player.min.js"></script>
<script>
  IPFSHLSPlayer.initializePlayer(video, {
    src: 'https://ipfs.io/ipfs/QmHash'
  });
</script>
```

##### After (v2.0):
```html
<link rel="stylesheet" href="ipfs-player.css">
<script src="ipfs-player.min.js"></script>
<script>
  IPFSPlayer.initializePlayer(video, {
    src: 'https://ipfs.io/ipfs/QmHash'
  });
</script>
```

#### Version Strategy
- v1.2.1: Current version (last ipfs-hls-player release)
- v2.0.0: First ipfs-player release (breaking change)
- v2.1.0: DASH support added

#### External Repository Updates
After standardization, update references in consuming projects:
```javascript
// dlux-iov repository updates
js/ipfs-hls-player.min.js → js/ipfs-player.min.js
css/ipfs-hls-player.css → css/ipfs-player.css

// Update all imports and usages
window.IPFSHLSPlayer → window.IPFSPlayer
```

### Phase 1: Dual Engine Integration (Months 1-2)

**Goal**: Add DASH engine alongside existing HLS engine

```javascript
// Universal API - works with both formats
IPFSPlayer.initializePlayer(video, {
  src: 'https://ipfs.io/ipfs/QmHash/content',  // Could be .m3u8 or .mpd
  // Player automatically detects and uses correct engine
});
```

**Tasks**:
1. Integrate dash.js or Shaka Player as DASH engine
2. Keep Video.js VHS for HLS engine
3. Add format detection layer
4. Ensure both engines can coexist
5. Maintain single external API

### Phase 2: Unified Experience (Months 3-4)

**Goal**: Seamless experience regardless of format

**Features**:
```javascript
// Same API, automatic engine selection
const player = await IPFSPlayer.initializePlayer(video, {
  src: hlsOrDashUrl  // Player figures it out
});

// Unified methods work for both
player.setQuality('1080p');     // Works for HLS and DASH
player.setAudioTrack('english'); // DASH feature, gracefully handled for HLS
player.getAvailableQualities();  // Returns appropriate list for format
```

**Zero User Impact**:
- Existing HLS content continues working
- New DASH content automatically supported
- No code changes required for basic usage

### Phase 3: Advanced Capabilities (Months 5-6)

**Goal**: Leverage DASH for new platform features

**New Platform Features** (DASH-only):
```javascript
// Advanced features available when content is DASH
if (player.capabilities.multiAudio) {
  player.setAudioLanguage('es');  // Spanish audio track
}

if (player.capabilities.trickPlay) {
  player.enableThumbnailPreview(); // Scrubbing thumbnails
}

if (player.capabilities.multiPeriod) {
  player.insertAd(adManifest);     // Dynamic ad insertion
}
```

**Legacy Platform** (HLS) continues working exactly as before

## Required Changes

### 1. Universal Player Architecture

```javascript
// Universal player class supporting all formats
class IPFSPlayer {
  constructor() {
    this.hlsEngine = null;  // Video.js VHS
    this.dashEngine = null; // dash.js or Shaka
  }
  
  static async initializePlayer(element, options) {
    const format = await this.detectFormat(options.src);
    
    switch(format) {
      case 'hls':
        return this.initializeHLSEngine(element, options);
      case 'dash':
        return this.initializeDASHEngine(element, options);
      case 'progressive':
        return this.initializeProgressivePlayer(element, options);
    }
  }
  
  // Unified API methods that work for both engines
  setQuality(quality) {
    if (this.hlsEngine) return this.hlsEngine.setQuality(quality);
    if (this.dashEngine) return this.dashEngine.setQuality(quality);
  }
}
```

### 2. Type Detection Updates

```javascript
// Add to magic byte detection
if (text.includes('<?xml') && text.includes('MPD')) {
  return 'application/dash+xml';
}

// File extension mapping
'.mpd': 'application/dash+xml'
```

### 3. Browser Capability Detection

```javascript
static canPlayDASH() {
  return !!(
    window.MediaSource && 
    typeof window.MediaSource.isTypeSupported === 'function' &&
    window.MediaSource.isTypeSupported('video/mp4; codecs="avc1.42E01E"')
  );
}
```

## IPFS-Specific Implementation Details

### Manifest Format Comparison

**HLS (Current Implementation)**:
```m3u8
#EXTM3U
#EXTINF:10.0,
https://ipfs.io/ipfs/QmSegment1CID
#EXTINF:10.0,
https://ipfs.io/ipfs/QmSegment2CID
```
- Simple text format
- Direct CID URLs in playlist
- Easy text manipulation

**DASH (New Implementation)**:
```xml
<?xml version="1.0"?>
<MPD xmlns="urn:mpeg:dash:schema:mpd:2011">
  <BaseURL>https://ipfs.io/ipfs/</BaseURL>
  <Period>
    <AdaptationSet>
      <Representation>
        <SegmentList>
          <SegmentURL media="QmSegment1CID"/>
          <SegmentURL media="QmSegment2CID"/>
        </SegmentList>
      </Representation>
    </AdaptationSet>
  </Period>
</MPD>
```
- XML format (more complex but more flexible)
- Structured segment references
- Requires XML parsing/manipulation

### Implementation Approach

**Reusing HLS Implementation** ✅:
1. **Same CID concept**: Each segment gets uploaded to IPFS
2. **Same rewriting need**: Replace relative paths with IPFS URLs
3. **Same segment format**: Can use fragmented MP4 (.m4s files)
4. **Same upload workflow**: Generate → Upload → Get CIDs → Rewrite manifest

**Key Differences to Handle** ⚠️:
1. **XML vs Text**: Need XML parser instead of line-by-line text processing
2. **SegmentList vs SegmentTemplate**: Must use explicit SegmentList for CIDs (templates won't work)
3. **Initialization segments**: DASH separates init segments from media segments
4. **Multiple representations**: DASH typically has multiple quality levels in one manifest

### FFmpeg Generation Commands

```bash
# Current HLS generation
ffmpeg -i input.mp4 -c:v h264 -hls_time 10 -hls_list_size 0 -f hls output.m3u8

# DASH generation for IPFS (avoiding templates)
ffmpeg -i input.mp4 \
  -c:v h264 -c:a aac \
  -use_template 0 \      # Disable template naming
  -use_timeline 0 \       # Use SegmentList instead
  -single_file 0 \        # Separate segment files
  -seg_duration 10 \      # 10 second segments
  -adaptation_sets "id=0,streams=v id=1,streams=a" \
  -f dash output.mpd
```

### Manifest Rewriting Process

**Step-by-step DASH for IPFS**:
```python
# Pseudo-code matching HLS implementation pattern
def create_ipfs_dash_manifest(original_mpd, segment_files):
    # 1. Parse original MPD
    mpd = parse_xml(original_mpd)
    
    # 2. Upload segments and collect CIDs (same as HLS)
    cid_map = {}
    for segment in segment_files:
        cid = ipfs_add(segment)
        cid_map[segment] = cid
    
    # 3. Replace SegmentTemplate with SegmentList
    for representation in mpd.find_all('Representation'):
        # Remove template-based approach
        representation.remove('SegmentTemplate')
        
        # Add explicit segment list with CIDs
        segment_list = create_element('SegmentList')
        for segment, cid in cid_map.items():
            segment_url = create_element('SegmentURL')
            segment_url.set('media', f'https://ipfs.io/ipfs/{cid}')
            segment_list.append(segment_url)
        
        representation.append(segment_list)
    
    return mpd.to_string()
```

### Detection and Type Identification

**Magic Byte Detection for DASH**:
```javascript
// Add to existing detectFromContent method
static async detectFromContent(url) {
  // ... existing code ...
  
  // Check for DASH MPD (XML format)
  if (bytes[0] === 0x3C && bytes[1] === 0x3F) { // <?xml
    const text = new TextDecoder().decode(bytes);
    if (text.includes('<MPD') || text.includes('urn:mpeg:dash:schema:mpd')) {
      return 'application/dash+xml';
    }
  }
  
  // File extension detection
  if (url.includes('.mpd')) {
    return 'application/dash+xml';
  }
}
```

### Practical Implementation Example

**Complete DASH for IPFS Workflow**:
```bash
#!/bin/bash

# 1. Generate DASH content with explicit segments
ffmpeg -i input.mp4 \
  -map 0:v:0 -map 0:a:0 \
  -c:v h264 -b:v:0 2000k \
  -c:a aac -b:a:0 128k \
  -use_template 0 -use_timeline 0 \
  -seg_duration 10 \
  -f dash \
  output.mpd

# 2. Upload init segments
INIT_VIDEO_CID=$(ipfs add -q init-stream0.m4s)
INIT_AUDIO_CID=$(ipfs add -q init-stream1.m4s)

# 3. Upload media segments and collect CIDs
echo "video_segments:" > cid_map.yaml
for segment in chunk-stream0-*.m4s; do
  CID=$(ipfs add -q "$segment")
  echo "  - $CID" >> cid_map.yaml
done

echo "audio_segments:" >> cid_map.yaml
for segment in chunk-stream1-*.m4s; do
  CID=$(ipfs add -q "$segment")
  echo "  - $CID" >> cid_map.yaml
done

# 4. Rewrite MPD with CIDs (Python script)
python3 ipfs_dash_rewriter.py output.mpd cid_map.yaml > ipfs_output.mpd

# 5. Upload final MPD
MPD_CID=$(ipfs add -q ipfs_output.mpd)
echo "DASH manifest CID: $MPD_CID"
echo "Playback URL: https://ipfs.io/ipfs/$MPD_CID"
```

### Key Technical Considerations

1. **Segment Naming**: DASH doesn't require sequential naming, perfect for CIDs
2. **Multiple Bitrates**: Single MPD can reference segments at different qualities
3. **Codec Flexibility**: Same segments work with any codec (H.264, VP9, AV1)
4. **Initialization Segments**: Separate init segments contain codec configuration
5. **Timeline Handling**: Use SegmentList for explicit CID mapping (not SegmentTemplate)

## Testing Plan

### Browser Compatibility Matrix

| Browser | HLS Today (v1.x) | HLS Future (v2.x) | DASH Future (v2.x) | Progressive (v1.x) | Progressive (v2.x) |
|---------|------------------|-------------------|-------------------|--------------------|--------------------|
| Chrome | Video.js | Video.js | dash.js/Shaka | Video.js | Video.js |
| Firefox | Video.js | Video.js | dash.js/Shaka | Video.js | Video.js |
| Safari | Native | Native* | dash.js/Shaka | Native | Video.js |
| Edge | Video.js | Video.js | dash.js/Shaka | Video.js | Video.js |
| iOS Safari | Native | Native* | dash.js/Shaka | Native | Video.js |

*Safari must use native for HLS due to Video.js 8.x limitations

### Performance Metrics

**Benchmark Requirements**:
- Time to first frame (< 2s)
- Quality switch time (< 500ms)
- Manifest parsing speed
- Memory consumption
- CPU usage during playback

### Migration Validation

1. **Content Parity**: Ensure DASH versions match HLS quality
2. **Gateway Compatibility**: Test with major IPFS gateways
3. **Fallback Testing**: Verify HLS fallback works
4. **User Experience**: No degradation in UX

## Risk Assessment

### High Risks
- **Content Migration**: Existing HLS content needs conversion
- **Player Size**: DASH libraries are larger (dash.js ~500KB)

### Medium Risks
- **Tooling Gap**: Fewer DASH encoding tools than HLS
- **Learning Curve**: DASH is more complex than HLS
- **Gateway Support**: Some gateways may need updates

### Low Risks
- **Standards Change**: DASH is ISO standard, stable
- **Codec Support**: Already handled by browsers
- **Performance**: DASH generally performs better

## Resource Requirements

### Development Effort

**Team Size**: 2-3 developers
**Duration**: 12-18 months total
**Skills Required**:
- Video streaming expertise
- DASH/MSE knowledge
- IPFS understanding
- Cross-browser testing

### Infrastructure

- **Testing Devices**: Safari, iOS devices for fallback testing
- **CDN/Gateway**: Test infrastructure for DASH segments
- **Encoding Pipeline**: DASH transcoding capability

### Documentation Needs

1. **Migration Guide**: For content creators
2. **API Documentation**: New DASH methods
3. **Troubleshooting**: DASH-specific issues
4. **Best Practices**: IPFS DASH optimization

## Success Criteria

### Phase 1 Success
- ✅ DASH playback works in Chrome/Firefox
- ✅ HLS fallback works in Safari
- ✅ No regression in existing functionality
- ✅ Bundle size < 1MB

### Phase 2 Success
- ✅ 50% of users on DASH
- ✅ Migration tools available
- ✅ Performance improvements measurable
- ✅ Community adoption begins

### Phase 3 Success
- ✅ 80% of users on DASH
- ✅ HLS marked as legacy
- ✅ Advanced DASH features enabled
- ✅ Recognized as IPFS video standard

## Conclusion

The Universal IPFS Video Player represents the evolution of video streaming for decentralized platforms:

### Key Principles
- **No Migration Required**: HLS content remains on legacy platform, DASH enables new platform
- **Single Player Solution**: One player handles all formats seamlessly
- **Progressive Enhancement**: Basic features work everywhere, advanced features when available
- **User Transparent**: Same API regardless of underlying format

### Benefits
- **Legacy Platform**: All existing HLS content continues working without changes
- **New Platform**: DASH enables next-generation streaming capabilities
- **Developer Experience**: Single API to learn and maintain
- **Future Proof**: Ready for new codecs and streaming innovations

This approach ensures that IPFS video delivery can serve both current needs (legacy HLS content) and future requirements (advanced DASH features) without forcing a disruptive migration. The universal player becomes the bridge between platforms, providing the best possible experience based on the content format.

---

*This is a living document that should be updated as the DASH ecosystem evolves and IPFS requirements become clearer.*