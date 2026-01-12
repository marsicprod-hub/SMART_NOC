# SMART_NOC Next-Gen UI - Quick Reference Guide

## ?? Color Palette Quick Reference

### Core Colors
| Color | Hex | Usage | Example |
|-------|-----|-------|---------|
| **Blue** | #00B4FF | Links, Primary Actions, Info | Dashboard header, CTA buttons |
| **Red** | #FF3B30 | Errors, Alerts, Active Issues | Error messages, "DOWN" status |
| **Green** | #34C759 | Success, Resolved | "UP" status, Success messages |
| **Orange** | #FF9500 | Warnings, MTTR | "DEGRADED" status, Time metrics |
| **Purple** | #5856D6 | Accent, SLA Compliance | KPI accents |
| **Pink** | #FF2D55 | Critical Info | Root cause alerts |

### Background Colors
| Color | Hex | Usage |
|-------|-----|-------|
| Light Card BG | #E8F3F9 | Card backgrounds |
| Dark BG | #0D1B2A | Main backgrounds, panels |
| Card Border | #60B4FF | Card borders |

### Text Colors
| Color | Hex | Usage |
|-------|-----|-------|
| Primary Text | #0F172A | Main content |
| Secondary Text | #64748B | Secondary content |
| Tertiary Text | #94A3B8 | Hints, disabled |
| Light Text | #E2E8F0 | Text on dark |

---

## ?? Typography Scale

```
28px Bold        ? Page Titles ("NOC COMMAND CENTER")
18px Bold        ? Section Headings
15px SemiBold    ? Subsection Titles
14px Regular     ? Large Body Text
13px Regular     ? Standard Body Text
12px SemiBold    ? Labels & Headers (with letter-spacing)
11px Regular     ? Small Text & Hints
12px Consolas    ? Code & Technical Content
```

**Font Family**: Inter (primary), Consolas (code)

---

## ?? Component Specifications

### Button States

#### Primary (Accent)
```
Idle: Blue background, white text, 44px height min
Hover: Darker blue
Pressed: Even darker
Disabled: Gray, 50% opacity
```

#### Secondary (Subtle)
```
Idle: Transparent, blue border, blue text
Hover: Light blue fill
Pressed: Darker blue
Disabled: Gray, 50% opacity
```

#### Danger (Destructive)
```
Idle: Light red background, red text
Hover: Darker red
Pressed: Even darker
Disabled: Gray, 50% opacity
```

### Cards
```
Background: #E8F3F9
Border: 1px #60B4FF
Radius: 12px
Padding: 20px
Shadow: ThemeShadow with Z-depth
```

### Input Fields
```
Background: #F5F5F5
Border: 1px #60B4FF
Radius: 8px
Padding: 12px (horizontal), 10px (vertical)
Placeholder Color: #94A3B8
```

---

## ?? Dashboard Layout

```
???????????????????????????????????????????????
? TITLE                          [SEARCH BAR] ?
???????????????????????????????????????????????
? [KPI] [KPI] [KPI] [KPI] [KPI]               ?
???????????????????????????????????????????????
? [CHART..................]  [PIE CHART]      ?
???????????????????????????????????????????????
? [LIST..............] [LIST..............] ?
???????????????????????????????????????????????
```

---

## ??? Page Hierarchy

### Dashboard
- Page Title (28px)
- Subtitle (14px)
- 5 KPI Cards (Blue, Red, Green, Orange, Purple)
- Charts & Analytics
- Activity Logs

### History
- Page Title (28px)
- Summary Cards (Total, Open, Closed)
- Toolbar (Search, Filters, Export, Import)
- Data Grid
- Status Badges

### Create Ticket
- 3-Column Layout
- Data Ingestion (Left)
- Form Fields (Center)
- Preview (Right)
- Color-coded Drop Zones

### Ticket Details
- Title + Status Badge
- 3 KPI Cards
- Root Cause Alert (Red)
- Timeline (Color-coded)
- Impacted Services

### Live Map
- Header Panel (Blue border)
- Filter Controls
- Map (Full screen)
- Loading Overlay

---

## ? Key Design Principles

### 1. **Clarity**
- Clear visual hierarchy
- Meaningful icons
- Appropriate colors
- Readable typography

### 2. **Efficiency**
- Quick scanning with color coding
- Status indicators at a glance
- Organized information
- Fast navigation

### 3. **Consistency**
- Same styles across pages
- Unified color palette
- Standardized spacing
- Predictable patterns

### 4. **Accessibility**
- 4.5:1 contrast ratio
- 44px touch targets
- Clear focus indicators
- Meaningful alt text

---

## ?? Status Indicators

### Status Badges
```
DOWN/ACTIVE          ? Red (#FF3B30)
UP/RESOLVED         ? Green (#34C759)
DEGRADED/FLAPPING   ? Orange (#FF9500)
CANCEL              ? Gray (#64748B)
```

### Timeline Colors
```
Event Start (Occur)     ? Red (#FF3B30)
Team Dispatch          ? Blue (#00B4FF)
Event End (Closed)     ? Green (#34C759)
Connector Line         ? Gray (#E5E7EB)
```

---

## ?? Spacing Grid (8px Base)

```
4px    - Minimal spacing
8px    - Tight spacing
12px   - Comfortable spacing
16px   - Standard spacing
20px   - Card internal padding
24px   - Section spacing
28px   - Large section spacing
32px   - Page padding
```

---

## ?? Styling Examples

### KPI Card
```xaml
<Border Style="{StaticResource FloatingGlassCard}">
    <StackPanel>
        <TextBlock Text="LABEL" Style="{StaticResource KpiLabelStyle}"/>
        <TextBlock Text="123" Style="{StaticResource KpiValueStyle}" 
                   Foreground="#00B4FF"/>
    </StackPanel>
</Border>
```

### Status Badge
```xaml
<Border Background="#FFE8E6" BorderBrush="#FF3B30" 
        BorderThickness="1" CornerRadius="6" Padding="10,4">
    <TextBlock Text="DOWN" FontWeight="Bold" Foreground="#FF3B30"/>
</Border>
```

### Button (Primary)
```xaml
<Button Style="{StaticResource AccentButtonStyle}" 
        Height="44" CornerRadius="8">
    <StackPanel Orientation="Horizontal" Spacing="8">
        <FontIcon Glyph="&#xE710;" FontSize="16"/>
        <TextBlock Text="ACTION"/>
    </StackPanel>
</Button>
```

---

## ?? Quick Tips

1. **For Emphasis**: Use larger font + bold weight + color accent
2. **For Groups**: Use cards with consistent styling
3. **For Status**: Use color + icon + badge together
4. **For Navigation**: Use consistent placement + highlighting
5. **For Forms**: Use light background + blue borders
6. **For Alerts**: Use red/orange with icons + borders
7. **For Success**: Use green color + checkmark icon
8. **For Loading**: Use blue progress indicator + message

---

## ?? Accessibility Checklist

- [ ] Text contrast is 4.5:1 minimum
- [ ] All buttons are 44px or larger
- [ ] Focus indicators are visible
- [ ] Color isn't the only differentiator
- [ ] Icons have supporting text
- [ ] Font sizes are readable (minimum 11px)
- [ ] Whitespace provides breathing room
- [ ] Animations are smooth (reduce-motion aware)

---

## ?? Responsive Breakpoints (Future)

```
Mobile:     < 768px
Tablet:     768px - 1024px
Desktop:    1024px - 1920px
Wide:       > 1920px
```

---

## ?? Resources

- **Color Palette**: Defined in App.xaml
- **Styles**: Browse Application.Resources in App.xaml
- **Examples**: Check any page's XAML for implementation
- **Detailed Guide**: See STYLE_GUIDE.md
- **Summary**: See UI_IMPROVEMENTS_SUMMARY.md

---

## ?? Troubleshooting

### Colors Look Different
? Check if theme resources are loaded in App.xaml

### Spacing Seems Off
? Verify using 8px, 12px, 16px, 20px, 24px units

### Text Not Readable
? Ensure minimum 11px, check contrast ratios

### Buttons Too Small
? Minimum 44x44px for touch targets

### Build Fails
? Check XAML syntax, closing tags, resource names

---

## ?? Contact & Support

For design questions or updates:
1. Check STYLE_GUIDE.md for specifications
2. Review UI_IMPROVEMENTS_SUMMARY.md for details
3. Inspect App.xaml for resource definitions
4. Test in application and report issues

---

**Last Updated**: 2025
**Version**: 1.0 (Initial Release)
**Status**: ? Complete & Production Ready
