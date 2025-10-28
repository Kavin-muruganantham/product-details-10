# Product Action Menu - Dynamic Implementation

## Overview
The product action menu is a horizontally-aligned, data-driven component that displays action buttons (Size Guide, Compare Color, Ask a Question, Share) for product pages. All icons and labels are fetched from configuration files, making the system fully dynamic and maintainable.

## Key Features

### ✅ Dynamic Configuration
- **Icon & Label Source**: All icons and labels are fetched from `src/config/productActionsConfig.js`
- **No Hardcoded Values**: Markup contains no hardcoded icons or text labels
- **Easy Updates**: Modify configuration file to automatically update UI across the entire application

### ✅ Horizontal Layout
- Icons and labels are displayed in a single horizontal row
- Each action button shows an icon paired with its label side-by-side
- Layout matches the reference design with consistent spacing

### ✅ Responsive Design
- Maintains horizontal alignment on all screen sizes
- Optimized spacing and font sizes for mobile, tablet, and desktop
- Horizontal scrolling enabled on smaller screens if needed
- No vertical stacking - keeps icon+label pairs in a line

### ✅ Icon Styling
- Uses Tabler Icons (react-icons/tb) matching the reference design
- Icons are visually paired with labels using flexbox
- Consistent icon sizing across all breakpoints
- Smooth hover effects and transitions

### ✅ Accessibility
- Proper ARIA labels for screen readers
- Keyboard navigation support with focus states
- Semantic HTML button elements
- Descriptive tooltips on hover

### ✅ Extensibility
- Support for category-specific actions
- Optional API integration for dynamic actions
- Configurable visibility rules per action
- Easy to add new actions via configuration

## File Structure

```
src/
├── config/
│   └── productActionsConfig.js      # Action configuration (NEW)
├── Product Details/
│   ├── sections/
│   │   └── ProductDetails.js        # Component implementation (UPDATED)
│   └── styles/
│       └── ProductDetails.css       # Styles with horizontal layout (UPDATED)
```

## Configuration File

**Location**: `src/config/productActionsConfig.js`

### Structure
```javascript
export const PRODUCT_ACTIONS_CONFIG = [
  {
    id: 'size-guide',              // Unique identifier
    label: 'Size Guide',            // Display text
    icon: TbRulerMeasure,          // Icon component from react-icons
    action: 'sizeGuide',           // Action handler name
    enabled: true,                 // Toggle visibility
    ariaLabel: 'Open size guide',  // Accessibility label
    order: 1,                      // Display order
    tooltip: 'View sizing information',
    visibleForCategories: ['apparel', 'footwear']  // Category filter
  },
  // ... more actions
];
```

### Helper Functions
- `getProductActions(categorySlug)` - Get filtered and sorted actions
- `getProductActionById(actionId)` - Get specific action by ID
- `fetchProductActionsFromAPI()` - Future API integration placeholder

## Component Implementation

### ProductActionButtons Component

**Location**: `src/Product Details/sections/ProductDetails.js`

The component:
1. Imports configuration from `productActionsConfig.js`
2. Fetches enabled actions using `getProductActions()`
3. Maps through actions to render icon+label pairs
4. Handles click events dynamically

```javascript
const ProductActionButtons = ({ product, onActionClick }) => {
  const categorySlug = product?.category?.slug || null;
  const actionButtons = getProductActions(categorySlug);
  
  return (
    <div className="product-action-buttons">
      {actionButtons.map((button) => {
        const IconComponent = button.icon;
        return (
          <button key={button.id} className="action-button">
            <IconComponent className="action-icon" />
            <span className="action-label">{button.label}</span>
          </button>
        );
      })}
    </div>
  );
};
```

## CSS Implementation

**Location**: `src/Product Details/styles/ProductDetails.css`

### Key Styles
```css
.product-action-buttons {
  display: flex;
  flex-direction: row;        /* Horizontal layout */
  align-items: center;
  gap: 24px;                  /* Spacing between actions */
  overflow-x: auto;           /* Enable scrolling on mobile */
}

.action-button {
  display: flex;
  flex-direction: row;        /* Icon + Label horizontal */
  align-items: center;
  gap: 8px;                   /* Icon-label spacing */
  white-space: nowrap;        /* Prevent text wrapping */
}
```

### Responsive Breakpoints
- **Desktop (1024px+)**: 24px gap, 14px font, 20px icons
- **Tablet (768-1024px)**: 16px gap, 13px font, 18px icons
- **Mobile (480-768px)**: 12px gap, 12px font, 17px icons
- **Small Mobile (<480px)**: 8px gap, 10.5px font, 16px icons

## How to Update Actions

### Adding a New Action
1. Open `src/config/productActionsConfig.js`
2. Import the icon: `import { TbIconName } from 'react-icons/tb';`
3. Add new action object to `PRODUCT_ACTIONS_CONFIG` array:

```javascript
{
  id: 'new-action',
  label: 'New Action',
  icon: TbIconName,
  action: 'newAction',
  enabled: true,
  ariaLabel: 'Description for screen readers',
  order: 5,
  tooltip: 'Tooltip text',
  visibleForCategories: []
}
```

### Changing Action Order
Update the `order` property in the configuration:
```javascript
{ id: 'size-guide', order: 1 }
{ id: 'compare-color', order: 2 }
```

### Disabling an Action
Set `enabled: false` in configuration:
```javascript
{ id: 'ask-question', enabled: false }
```

### Category-Specific Actions
Specify categories in `visibleForCategories`:
```javascript
{ 
  id: 'size-guide', 
  visibleForCategories: ['apparel', 'footwear']  // Only show for these categories
}
```

## Icon Library

The implementation uses **Tabler Icons** (react-icons/tb) which match the reference design:

- **TbRulerMeasure** - Size Guide (ruler icon)
- **TbPalette** - Compare Color (palette icon)
- **TbMessageQuestion** - Ask a Question (question bubble icon)
- **TbShare3** - Share (share icon)

To use different icons, import from react-icons and update the configuration.

## Testing

### Visual Testing
1. Check horizontal alignment on desktop, tablet, and mobile
2. Verify icon+label pairs stay together
3. Test hover states and interactions
4. Confirm proper spacing between actions

### Functional Testing
1. Click each action button to verify handlers fire
2. Test category filtering by setting different product categories
3. Disable actions and verify they don't render
4. Change action order and verify correct display

### Responsive Testing
Breakpoints to test:
- 1200px+ (Desktop)
- 768px-1200px (Tablet)
- 480px-768px (Mobile)
- 380px-480px (Small mobile)

## Future Enhancements

### API Integration
Implement `fetchProductActionsFromAPI()` to fetch actions from backend:
```javascript
const actions = await fetchProductActionsFromAPI(shopId, productId);
```

### Dynamic Icons
Store icon names as strings and map to components:
```javascript
const iconMap = {
  'ruler': TbRulerMeasure,
  'palette': TbPalette,
  // ...
};
```

### Internationalization (i18n)
Add translation keys to configuration:
```javascript
{ 
  id: 'size-guide',
  labelKey: 'product.actions.sizeGuide',
  label: 'Size Guide'  // Fallback
}
```

### Analytics Tracking
Track action clicks:
```javascript
onClick={() => {
  trackEvent('product_action_click', { action: button.id });
  handleButtonClick(button);
}}
```

## Troubleshooting

### Icons Not Displaying
- Verify `react-icons` package is installed: `npm install react-icons`
- Check import statement in `productActionsConfig.js`

### Actions Not Rendering
- Check `enabled: true` in configuration
- Verify category filtering logic
- Console log `getProductActions()` output

### Layout Issues
- Clear browser cache
- Check for conflicting CSS
- Verify no inline styles overriding classes

## Support

For questions or issues:
1. Check configuration syntax in `productActionsConfig.js`
2. Review console for errors
3. Verify icon imports from correct packages
4. Test in different browsers and screen sizes

---

**Last Updated**: October 27, 2025
**Version**: 1.0.0
