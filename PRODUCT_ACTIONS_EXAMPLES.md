// Example: How to customize the Product Action Menu

// ============================================
// 1. ADDING A NEW ACTION
// ============================================
// File: src/config/productActionsConfig.js

// Step 1: Import the icon
import { TbHeart } from 'react-icons/tb';

// Step 2: Add to PRODUCT_ACTIONS_CONFIG array
{
  id: 'add-to-wishlist',
  label: 'Add to Wishlist',
  icon: TbHeart,
  action: 'addToWishlist',
  enabled: true,
  ariaLabel: 'Add product to wishlist',
  order: 5,
  tooltip: 'Save for later',
  visibleForCategories: []
}

// ============================================
// 2. CHANGING ICON FOR EXISTING ACTION
// ============================================
// Replace the icon import and reference

// Old:
import { TbRulerMeasure } from 'react-icons/tb';
{
  id: 'size-guide',
  icon: TbRulerMeasure,
  // ...
}

// New:
import { TbDimensions } from 'react-icons/tb';
{
  id: 'size-guide',
  icon: TbDimensions,
  // ...
}

// ============================================
// 3. CHANGING ACTION LABELS
// ============================================
// Simply update the label property

// Before:
{ id: 'ask-question', label: 'Ask a Question' }

// After:
{ id: 'ask-question', label: 'Contact Us' }

// ============================================
// 4. REORDERING ACTIONS
// ============================================
// Change the order property

{
  id: 'share',
  order: 1  // Now appears first
},
{
  id: 'size-guide',
  order: 2  // Now appears second
}

// ============================================
// 5. CATEGORY-SPECIFIC ACTIONS
// ============================================
// Show Size Guide only for apparel and footwear

{
  id: 'size-guide',
  label: 'Size Guide',
  visibleForCategories: ['apparel', 'footwear', 'accessories']
}

// Show Color Comparison only for home decor
{
  id: 'compare-color',
  label: 'Compare Color',
  visibleForCategories: ['home-decor', 'furniture']
}

// ============================================
// 6. DISABLING ACTIONS TEMPORARILY
// ============================================
// Set enabled to false

{
  id: 'compare-color',
  label: 'Compare Color',
  enabled: false,  // Will not render
  // ...
}

// ============================================
// 7. ADDING CUSTOM ACTION HANDLERS
// ============================================
// File: src/Product Details/sections/ProductDetails.js

const handleActionClick = (actionType, button, product) => {
  switch (actionType) {
    case 'addToWishlist':
      // Custom wishlist logic
      console.log('Adding to wishlist:', product.name);
      addToWishlist(product.id);
      break;
      
    case 'sizeGuide':
      // Open size guide modal
      setShowSizeGuideModal(true);
      break;
      
    case 'compareColor':
      // Navigate to color comparison
      navigate(`/products/${product.id}/colors`);
      break;
      
    case 'askQuestion':
      // Open contact form
      setShowContactModal(true);
      break;
      
    case 'share':
      // Native share or copy link
      if (navigator.share) {
        navigator.share({
          title: product.name,
          url: window.location.href
        });
      }
      break;
      
    default:
      console.log('Unknown action:', actionType);
  }
};

// ============================================
// 8. FETCHING ACTIONS FROM API (FUTURE)
// ============================================
// File: src/config/productActionsConfig.js

export const fetchProductActionsFromAPI = async (shopId, productId) => {
  try {
    const response = await fetch(
      `https://api.example.com/shops/${shopId}/products/${productId}/actions`
    );
    const data = await response.json();
    
    // Map API response to internal structure
    return data.actions.map(action => ({
      id: action.id,
      label: action.displayName,
      icon: iconMap[action.iconName], // Map string to icon component
      action: action.handlerName,
      enabled: action.isEnabled,
      ariaLabel: action.accessibilityLabel,
      order: action.sortOrder,
      tooltip: action.tooltipText,
      visibleForCategories: action.categories
    }));
  } catch (error) {
    console.error('Error fetching actions:', error);
    // Fallback to static config
    return PRODUCT_ACTIONS_CONFIG;
  }
};

// Usage in component:
useEffect(() => {
  const loadActions = async () => {
    const actions = await fetchProductActionsFromAPI(shopId, product.id);
    setProductActions(actions);
  };
  loadActions();
}, [product.id]);

// ============================================
// 9. ICON MAPPING FOR API INTEGRATION
// ============================================
import { 
  TbRulerMeasure, 
  TbPalette, 
  TbMessageQuestion, 
  TbShare3,
  TbHeart,
  TbShoppingCart
} from 'react-icons/tb';

const iconMap = {
  'ruler': TbRulerMeasure,
  'palette': TbPalette,
  'question': TbMessageQuestion,
  'share': TbShare3,
  'heart': TbHeart,
  'cart': TbShoppingCart
};

// In API response:
// { iconName: 'ruler' } -> maps to -> TbRulerMeasure

// ============================================
// 10. STYLING CUSTOMIZATION
// ============================================
// File: src/Product Details/styles/ProductDetails.css

/* Change hover color */
.action-button:hover {
  background-color: #e3f2fd;  /* Light blue instead of gray */
}

/* Change icon color */
.action-icon {
  color: #2196F3;  /* Blue icons */
}

/* Add border to buttons */
.action-button {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
}

/* Larger gaps between actions */
.product-action-buttons {
  gap: 32px;  /* Increased from 24px */
}

/* Different font weight */
.action-label {
  font-weight: 600;  /* Bolder text */
}

// ============================================
// 11. TESTING YOUR CHANGES
// ============================================

// Test 1: Console log the actions
console.log('Product Actions:', getProductActions());

// Test 2: Test with different categories
console.log('Apparel Actions:', getProductActions('apparel'));
console.log('Electronics Actions:', getProductActions('electronics'));

// Test 3: Get specific action
console.log('Size Guide:', getProductActionById('size-guide'));

// Test 4: Test action handler
handleActionClick('sizeGuide', getProductActionById('size-guide'), product);

// ============================================
// 12. EXAMPLE: COMPLETE NEW ACTION
// ============================================

// Step 1: Add to config (productActionsConfig.js)
import { TbDownload } from 'react-icons/tb';

{
  id: 'download-guide',
  label: 'Download Guide',
  icon: TbDownload,
  action: 'downloadGuide',
  enabled: true,
  ariaLabel: 'Download product guide PDF',
  order: 5,
  tooltip: 'Download product manual',
  visibleForCategories: ['electronics', 'appliances']
}

// Step 2: Add handler (ProductDetails.js)
const handleActionClick = (actionType, button, product) => {
  // ... existing cases
  
  case 'downloadGuide':
    // Download PDF guide
    const guideUrl = product.guideUrl || '/guides/default.pdf';
    window.open(guideUrl, '_blank');
    showSuccess('Guide download started!');
    break;
};

// That's it! The action will automatically appear in the UI.
// No changes needed to the component markup.

// ============================================
// REMEMBER:
// - Always import icons from 'react-icons/tb' for consistency
// - Use clear, user-friendly labels (no jargon)
// - Test on mobile and desktop
// - Set appropriate aria-labels for accessibility
// - Use enabled: false to temporarily hide actions
// ============================================
