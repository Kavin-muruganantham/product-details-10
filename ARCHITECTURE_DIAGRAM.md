# Product Action Menu - Architecture Diagram

## Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Configuration Layer                          │
│  src/config/productActionsConfig.js                             │
│                                                                   │
│  PRODUCT_ACTIONS_CONFIG = [                                     │
│    { id, label, icon, action, enabled, order, ... }            │
│  ]                                                               │
│                                                                   │
│  Helper Functions:                                               │
│  • getProductActions(categorySlug) → filtered actions           │
│  • getProductActionById(id) → specific action                   │
│  • fetchProductActionsFromAPI() → future API integration        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            │ Import & Fetch
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Component Layer                              │
│  src/Product Details/sections/ProductDetails.js                │
│                                                                   │
│  ProductActionButtons Component                                 │
│  ├─ Fetches: getProductActions(categorySlug)                   │
│  ├─ Maps through actions                                        │
│  ├─ Renders icon + label pairs                                  │
│  └─ Handles click events                                        │
│                                                                   │
│  JSX Structure:                                                  │
│  <div className="product-action-buttons">                       │
│    {actions.map(action =>                                       │
│      <button>                                                    │
│        <IconComponent />                                         │
│        <span>{label}</span>                                     │
│      </button>                                                   │
│    )}                                                            │
│  </div>                                                          │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            │ Renders with classes
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Styling Layer                               │
│  src/Product Details/styles/ProductDetails.css                 │
│                                                                   │
│  .product-action-buttons                                        │
│  ├─ display: flex                                               │
│  ├─ flex-direction: row                                         │
│  ├─ gap: 24px (responsive)                                      │
│  └─ overflow-x: auto                                            │
│                                                                   │
│  .action-button                                                  │
│  ├─ display: flex                                               │
│  ├─ flex-direction: row                                         │
│  ├─ align-items: center                                         │
│  ├─ gap: 8px                                                    │
│  └─ hover effects                                               │
│                                                                   │
│  Responsive Breakpoints:                                         │
│  • @media (max-width: 1024px)                                   │
│  • @media (max-width: 768px)                                    │
│  • @media (max-width: 600px)                                    │
│  • @media (max-width: 480px)                                    │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            │ Renders in browser
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                        User Interface                            │
│                                                                   │
│  ┌──────────┬──────────┬──────────┬──────────┐                │
│  │ 📏       │ 🎨       │ ❓       │ 🔗       │                │
│  │ Size     │ Compare  │ Ask a    │ Share    │                │
│  │ Guide    │ Color    │ Question │          │                │
│  └──────────┴──────────┴──────────┴──────────┘                │
│                                                                   │
│  Horizontal Layout • Hover Effects • Click Handlers             │
└─────────────────────────────────────────────────────────────────┘
```

---

## Component Hierarchy

```
ProductDetails (main component)
│
├── ProductImages
│
├── ProductInfo
│   ├── Breadcrumb
│   ├── Title
│   ├── Rating
│   ├── Price
│   ├── Description
│   │
│   ├── ProductActionButtons ◄── Our Component
│   │   │
│   │   ├── Action Button 1 (Size Guide)
│   │   │   ├── Icon (TbRulerMeasure)
│   │   │   └── Label ("Size Guide")
│   │   │
│   │   ├── Action Button 2 (Compare Color)
│   │   │   ├── Icon (TbPalette)
│   │   │   └── Label ("Compare Color")
│   │   │
│   │   ├── Action Button 3 (Ask a Question)
│   │   │   ├── Icon (TbMessageQuestion)
│   │   │   └── Label ("Ask a Question")
│   │   │
│   │   └── Action Button 4 (Share)
│   │       ├── Icon (TbShare3)
│   │       └── Label ("Share")
│   │
│   ├── Quantity Selector
│   ├── Add to Cart Button
│   └── Buy Now Button
│
└── Related Products
```

---

## Update Flow Diagram

### Scenario: Adding a New Action

```
Developer Action:
┌─────────────────────────────────┐
│ 1. Edit config file             │
│    Add new action object        │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│ 2. Configuration Updates        │
│    PRODUCT_ACTIONS_CONFIG       │
│    now includes new action      │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│ 3. Component Fetches Actions    │
│    getProductActions() returns  │
│    updated array with new action│
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│ 4. Component Re-renders         │
│    .map() iterates over all     │
│    actions including new one    │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│ 5. UI Updates Automatically     │
│    New action appears in menu   │
│    No markup changes needed     │
└─────────────────────────────────┘
```

---

## Responsive Behavior Diagram

### Desktop (>1024px)
```
┌───────────────────────────────────────────────────────────┐
│  📏 Size Guide    🎨 Compare Color    ❓ Ask Question    🔗 Share  │
│                                                           │
│  Gap: 24px | Font: 14px | Icons: 20px                   │
└───────────────────────────────────────────────────────────┘
```

### Tablet (768-1024px)
```
┌─────────────────────────────────────────────────────┐
│  📏 Size Guide   🎨 Compare   ❓ Ask   🔗 Share     │
│                                                     │
│  Gap: 16px | Font: 13px | Icons: 18px             │
└─────────────────────────────────────────────────────┘
```

### Mobile (480-768px)
```
┌───────────────────────────────────────────────┐
│  📏 Size   🎨 Color   ❓ Ask   🔗 Share      │
│                                  [scroll →]   │
│  Gap: 12px | Font: 12px | Icons: 17px       │
└───────────────────────────────────────────────┘
```

### Small Mobile (<480px)
```
┌────────────────────────────────────┐
│  📏 Size  🎨 Color  ❓ Ask  🔗    │
│                      [scroll →]    │
│  Gap: 8px | Font: 10.5px          │
└────────────────────────────────────┘
```

---

## State Management Flow

### Action Click Flow

```
User Clicks Action Button
        │
        ▼
onClick Handler Triggered
        │
        ▼
handleButtonClick(button)
        │
        ├─ Has custom handler? ─► Execute onActionClick callback
        │                          (passed from parent)
        │
        └─ No custom handler? ─► Execute default action:
                                  │
                                  ├─ sizeGuide → Log + Open modal
                                  ├─ compareColor → Log + Navigate
                                  ├─ askQuestion → Log + Open form
                                  └─ share → Native share or copy link
```

---

## Category Filtering Flow

```
Product Loaded
     │
     ▼
Extract Category Slug
     │
     ├─ product.category.slug
     ├─ product.categorySlug
     └─ null (show all)
     │
     ▼
getProductActions(categorySlug)
     │
     ▼
Filter Actions
     │
     ├─ Check enabled: true
     │
     ├─ Check category visibility:
     │   ├─ visibleForCategories = [] → Show for all
     │   └─ visibleForCategories = ['apparel'] → Show only if match
     │
     ▼
Return Filtered Actions
     │
     ▼
Component Renders Only Matching Actions
```

---

## File Relationships

```
Project Root
│
├── src/
│   ├── config/
│   │   ├── appIds.js
│   │   └── productActionsConfig.js ◄── Configuration Source
│   │
│   └── Product Details/
│       ├── sections/
│       │   └── ProductDetails.js ◄── Component Implementation
│       │
│       └── styles/
│           └── ProductDetails.css ◄── Styling
│
├── PRODUCT_ACTIONS_README.md ◄── Full Documentation
├── PRODUCT_ACTIONS_EXAMPLES.md ◄── Code Examples
├── IMPLEMENTATION_SUMMARY.md ◄── Quick Summary
└── ARCHITECTURE_DIAGRAM.md ◄── This File
```

---

## Icon Library Structure

```
react-icons/tb (Tabler Icons)
│
├── TbRulerMeasure  ────► Size Guide
├── TbPalette       ────► Compare Color
├── TbMessageQuestion ──► Ask a Question
└── TbShare3        ────► Share

Import Pattern:
import { TbIconName } from 'react-icons/tb';

Usage Pattern:
const IconComponent = action.icon;
<IconComponent className="action-icon" />
```

---

## CSS Class Structure

```
.product-action-buttons (container)
│
├── CSS Properties:
│   ├── display: flex
│   ├── flex-direction: row
│   ├── align-items: center
│   ├── gap: 24px
│   └── overflow-x: auto
│
└── Children:
    │
    └── .action-button (individual action)
        │
        ├── CSS Properties:
        │   ├── display: flex
        │   ├── flex-direction: row
        │   ├── gap: 8px
        │   └── cursor: pointer
        │
        └── Children:
            │
            ├── .action-icon (SVG icon)
            │   └── Properties: font-size, color
            │
            └── .action-label (text)
                └── Properties: font-size, font-weight
```

---

## Extensibility Points

```
1. Configuration Level:
   └── Add/modify PRODUCT_ACTIONS_CONFIG

2. Component Level:
   ├── Custom action handlers
   ├── Category filtering
   └── API integration

3. Styling Level:
   ├── Custom colors
   ├── Different layouts
   └── Animation effects

4. Future Enhancements:
   ├── API-driven actions
   ├── User-specific actions
   ├── A/B testing variants
   └── Analytics integration
```

---

**Visual Reference**: See `IMPLEMENTATION_SUMMARY.md` for requirements checklist  
**Code Examples**: See `PRODUCT_ACTIONS_EXAMPLES.md` for usage patterns  
**Full Docs**: See `PRODUCT_ACTIONS_README.md` for complete documentation
