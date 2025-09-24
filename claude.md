# Photo Collage Maker - Project Specifications

## Project Overview
A complete, production-ready, single-file photo collage maker for creating stunning social media content. Built as a single HTML file with embedded CSS and JavaScript, requiring no external dependencies.

## GitHub Repository
- **Repository URL**: https://github.com/agoagoagoago/photo
- **GitHub Username**: agoagoagoago
- **Primary File**: `index.html` (single-file application)
- **Branch**: main

## Technical Specifications

### Architecture
- **Single File**: Complete application in `index.html` (~2100+ lines)
- **No Dependencies**: Pure HTML/CSS/JavaScript, works entirely offline
- **Modern Standards**: ES6+, Canvas API, File API, Web Storage API
- **Performance**: Optimized with devicePixelRatio scaling, debounced rendering

### Core Features

#### 1. File Management
- **Drag & Drop Upload**: Full drag-and-drop support with visual feedback
- **Multiple File Support**: Batch upload with thumbnail management
- **EXIF Orientation**: Automatic image orientation correction
- **File Type Validation**: Image format validation and error handling

#### 2. Social Media Presets
- **Instagram Square**: 1080×1080 (1:1)
- **Instagram Portrait**: 1080×1350 (4:5)
- **Instagram Story/TikTok**: 1080×1920 (9:16)
- **LinkedIn Post**: 1200×627 (1.91:1)
- **Facebook Post**: 1200×630 (~1.91:1)
- **Custom Dimensions**: Manual width/height input with live preview

#### 3. Layout Templates
- **Single**: Full-frame single photo
- **Split Horizontal**: Side-by-side dual layout
- **Split Vertical**: Top-bottom dual layout
- **Grid 2×2**: Four-photo grid layout
- **Grid 3×3**: Nine-photo grid layout
- **Magazine**: One large photo with smaller accent photos

#### 4. Magic Auto-Design System
Intelligent design generation based on photo count:

**1 Photo Variations:**
- Minimal Focus (clean, subtle shadows)
- Bold Frame (gradient background, strong borders)
- Soft Glow (rounded corners, radial gradient)

**2 Photo Variations:**
- Side by Side (horizontal split, balanced)
- Top & Bottom (vertical split, gradient flow)
- Dynamic Duo (tight spacing, vibrant colors)

**3-4 Photo Variations:**
- Grid Perfect (2×2 equal spacing)
- Magazine Style (one large, others small)
- Tight Mosaic (minimal gaps, maximum impact)

**5+ Photo Variations:**
- Gallery Grid (3×3 balanced composition)
- Artistic Flow (magazine layout with flair)
- Compact Collage (tight grid, bold colors)

#### 5. Styling Controls

**Global Settings:**
- **Background**: Solid colors, linear gradients, radial gradients
- **Spacing**: 0-100px adjustable gaps between photos
- **Corner Radius**: 0-50px rounded corners
- **Canvas Dimensions**: Custom width/height with aspect ratio presets

**Photo Adjustments:**
- **Brightness**: 0-200% range
- **Contrast**: 0-200% range
- **Saturation**: 0-200% range
- **Real-time Preview**: Instant visual feedback

#### 6. Text & Branding
- **Text Layers**: Multiple text overlays with positioning
- **Font Controls**: System font stack, size (12-72px), color picker
- **Logo Upload**: PNG/SVG logo support with opacity control
- **Text Shadows**: Automatic shadows for better readability

#### 7. Preset System
- **Save Presets**: Store custom designs to localStorage
- **Load Presets**: Restore saved configurations
- **Delete Presets**: Manage saved presets
- **Persistent Storage**: Survives browser sessions

#### 8. Export System
- **High Resolution**: 2x devicePixelRatio for crisp output
- **Multiple Formats**: PNG (best quality), JPEG (smaller size), WebP (modern)
- **Quality Control**: JPEG quality slider (95% default)
- **Filename Convention**: `collage-{width}x{height}.{format}`

#### 9. User Experience

**Undo/Redo System:**
- **20-step History**: Comprehensive action tracking
- **Keyboard Shortcuts**: Ctrl+Z (undo), Shift+Ctrl+Z (redo)
- **State Management**: Non-destructive editing workflow

**Responsive Design:**
- **Desktop Layout**: Three-column grid (toolbar, canvas, controls)
- **Mobile Layout**: Single-column with collapsible accordions
- **Touch Support**: Mobile-optimized interactions

**Accessibility:**
- **Keyboard Navigation**: Full keyboard accessibility
- **ARIA Labels**: Screen reader support
- **Focus Management**: Visible focus states
- **Color Contrast**: WCAG AA compliant

**Theme System:**
- **Auto Detection**: Respects system preference (light/dark)
- **Manual Toggle**: Theme switching button
- **CSS Variables**: Consistent theming throughout

#### 10. Additional Features
- **Start Over Button**: Complete reset to default state
- **Toast Notifications**: User feedback with success/error states
- **Help Section**: Built-in usage tips and keyboard shortcuts
- **Loading States**: Visual feedback during processing
- **Error Handling**: Graceful failure management

## Color Palette
Professional curated colors for magic designs:
- Primary: `#6366f1` (Indigo)
- Purple: `#8b5cf6`
- Cyan: `#06b6d4`
- Green: `#10b981`
- Orange: `#f59e0b`
- Red: `#ef4444`

## Development Notes
- **Code Organization**: Well-structured with inline comments
- **Performance**: Debounced rendering, optimized canvas operations
- **Browser Support**: Modern evergreen browsers (Chrome, Firefox, Safari, Edge)
- **File Size**: ~2100 lines, approximately 80KB
- **No Build Process**: Direct deployment, works immediately

## Deployment
- **GitHub Pages Ready**: Can be deployed directly via GitHub Pages
- **CDN Compatible**: Can be hosted on any static hosting service
- **Offline Capable**: Works without internet connection
- **Zero Configuration**: No setup or build steps required

## Usage Instructions
1. Open `index.html` in any modern browser
2. Upload photos via drag-drop or file browser
3. Choose aspect ratio preset or custom dimensions
4. Click "Magic Auto-Design" for instant professional layouts
5. Customize spacing, corners, background, and photo adjustments
6. Add text and branding as needed
7. Export in preferred format and quality

## Future Enhancement Ideas
- Real-time collaboration features
- Additional social media platform presets
- Advanced text styling (fonts, effects)
- Shape masks and creative borders
- Batch processing capabilities
- Cloud storage integration
- More magic design variations

---

**Created with**: Claude Code (Anthropic)
**Last Updated**: 2025-01-24
**Version**: 1.0
**License**: Open source (repository dependent)