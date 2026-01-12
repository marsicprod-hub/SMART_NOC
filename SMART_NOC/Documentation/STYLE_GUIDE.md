# SMART_NOC Next-Gen UI - Visual Style Guide

## Design Overview

The SMART_NOC application has been elevated to enterprise-grade modern UI standards with a professional, clean aesthetic focused on clarity, efficiency, and visual appeal.

## Color System

### Primary Palette
```
Blue (Primary)       #00B4FF - Links, primary actions, information
Red (Error)          #FF3B30 - Errors, alerts, active incidents
Green (Success)      #34C759 - Resolution, completed states
Orange (Warning)     #FF9500 - Warnings, time-related metrics
Purple (Accent)      #5856D6 - Compliance, secondary emphasis
Pink (Highlight)     #FF2D55 - Critical information, root cause
```

### Secondary Palette
```
Light Card BG        #E8F3F9 - Card backgrounds, containers
Dark Card BG         #0D1B2A - Dark backgrounds, panels
Card Border          #60B4FF - Card borders, outlines
Button Hover         #20000000 - Transparent overlays
```

### Text Colors
```
Primary              #0F172A - Main body text (100% opacity)
Secondary           #64748B - Secondary text (75% opacity)
Tertiary            #94A3B8 - Disabled text (65% opacity)
Light               #E2E8F0 - Text on dark backgrounds (90% opacity)
White               #FFFFFF - High contrast text
```

## Typography

### Font Family
- **Primary**: Inter (Regular, SemiBold, Bold)
- **Code**: Consolas (for technical content, logs)

### Font Sizes & Usage
```
Page Title          28px Bold       Main page headers
Heading             18px Bold       Section headings
Subheading          15px SemiBold   Subsection titles
Body Large          14px Regular    Large body text
Body                13px Regular    Standard body text
Label               12px SemiBold   Labels, headers with spacing
Small               11px Regular    Small text, hints
Code/Mono           12px Regular    Technical content, logs
```

### Character Spacing
- Headings & Labels: 50 (for visual emphasis)
- Page titles: -20 to -30 (tight tracking)
- Navigation: 50 (emphasis)

## Component Styles

### Cards
```xaml
<!-- Modern Glass Card -->
Background: #E8F3F9
Border: #60B4FF (1px)
Radius: 12px
Padding: 20px
Shadow: ThemeShadow (depth)
```

### Buttons

#### Primary (Accent)
```xaml
Background: SystemControlBackgroundAccentBrush (blue)
Foreground: White
Padding: 16px horizontal, 12px vertical
Radius: 8px
Font: Inter SemiBold, 13px
```

#### Secondary (Subtle)
```xaml
Background: Transparent
Border: #60B4FF (1px)
Foreground: #64748B
Padding: 12px horizontal, 8px vertical
Radius: 8px
Font: Inter SemiBold, 12px
```

#### Tertiary (Glass)
```xaml
Background: #E8F3F9
Border: #60B4FF (1px)
Foreground: #0F172A
Padding: 14px horizontal, 10px vertical
Radius: 8px
Font: Inter SemiBold, 12px
```

#### Danger (Destructive)
```xaml
Background: #FFE8E6
Border: None
Foreground: #FF3B30
Padding: 14px horizontal, 10px vertical
Radius: 8px
Font: Inter SemiBold, 12px
```

### Input Fields (TextBox)
```xaml
Background: #F5F5F5
Border: #60B4FF
Radius: 8px
Padding: 12px horizontal, 10px vertical
PlaceholderText Color: #94A3B8
Font: Inter Regular, 13px
```

### Icons
- **Size Large**: 28-36px (headers, primary focus)
- **Size Medium**: 14-18px (labels, inline)
- **Size Small**: 10-12px (secondary, badges)
- **Color**: Contextual (matches nearby text/action)

## Spacing & Layout

### Padding Units (8px base)
- 4px - Extra tight spacing
- 8px - Small spacing
- 12px - Medium spacing
- 16px - Standard spacing
- 20px - Large spacing
- 24px - Extra large spacing
- 28-32px - Page padding/margins

### Card Styling
- Padding: 20px internal
- Border Radius: 12px
- Box Shadow: ThemeShadow with Translation="0,0,20"
- Border: 1px solid #60B4FF

### Grid Spacing
- Row Spacing: 24-28px (between major sections)
- Column Spacing: 16-20px (between columns)

## Status & State Indicators

### Status Colors
```
DOWN (Active)        #FF3B30 (Red)     - Alert
UP (Resolved)        #34C759 (Green)   - Success
DEGRADED             #FF9500 (Orange)  - Warning
CANCEL               #64748B (Gray)    - Disabled
```

### Badge Styling
```xaml
Background: Color with 0.15 opacity
Border: Solid 1px matching color
Radius: 6px
Padding: 10px horizontal, 4px vertical
Font: Inter Bold, 11px
```

### Timeline Indicators
```
Occur (Start)        #FF3B30 (Red)     - 12px circle
Dispatch             #00B4FF (Blue)    - 12px circle
Closed               #34C759 (Green)   - 12px circle
Connector            #E5E7EB (Gray)    - 2px line
```

## Animation Guidelines

### Transitions
- Page entrance: 400ms fade + translate
- Button hover: 150ms opacity/color fade
- Modal entrance: 300ms scale + fade

### Effect Application
```xaml
Show Animation:
- TranslationAnimation: 400ms, From="0, 20, 0"
- OpacityAnimation: 400ms, From="0" To="1.0"
```

## Accessibility Standards

### Minimum Touch Targets
- Buttons: 44x44px minimum
- Interactive elements: 36px minimum

### Text Contrast
- Normal text: 4.5:1 ratio
- Large text (18pt+): 3:1 ratio
- UI components: 3:1 ratio

### Color Alone
- Never use color as sole indicator
- Always pair with icons, text, or patterns

## Component Examples

### KPI Card
```
?? [Icon]  TOP PROBLEMATIC ?????????????
?          SEGMENTS                    ?
?                                      ?
?  [Icon] Segment Name    [Badge: 15] ?
?  [Icon] Segment Name    [Badge: 12] ?
?  [Icon] Segment Name    [Badge: 8]  ?
?                                      ?
????????????????????????????????????????
Background: #E8F3F9
Border: #60B4FF
```

### Status Badge
```
???????????????????
?  ? RESOLVED    ?
???????????????????
Background: #E8F3F9 with 0.15 opacity
Border: 1px #34C759
Color: #34C759
```

### Timeline Event
```
    ? ? 12px circle, color-coded
    ?  ? 2px connector
    ?
Event Title (11px, secondary text)
Event Time (13px, primary, bold)
```

### Filter Bar
```
[Search...] [Status ?] [Region ?] [Date] [Apply]
```

## Dark Mode Considerations

For future dark mode implementation:
```
Dark Background:  #0A0E27
Card Background:  #0D1B2A
Border Color:     #30B4FF (higher opacity)
Text Primary:     #F1F5F9
Text Secondary:   #CBD5E1
```

## Implementation Checklist

- [x] Color palette defined and applied
- [x] Typography hierarchy established
- [x] Component styles created
- [x] Spacing standardized
- [x] Accessibility considerations noted
- [x] Animation patterns defined
- [x] Status indicators styled
- [x] All pages updated to new design
- [x] Build validation successful

## Browser & Platform Support

- **Target Platform**: Windows 10+
- **Framework**: WinUI 3
- **Scaling**: 100% - 250% DPI awareness
- **Accessibility**: WCAG 2.1 Level AA

---

For questions or updates to this style guide, refer to `UI_IMPROVEMENTS_SUMMARY.md`
