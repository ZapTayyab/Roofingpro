Step 1: Customize Your Business Information

1. Open `config.js` in a text editor
2. Update the following values:

```javascript
const BUSINESS_CONFIG = {
  businessName: "Your Roofing Company",
  contactEmail: "your@email.com",
  contactPhone: "(555) YOUR-PHONE",
  businessAddress: "Your Business Address",
  primaryColor: "#1a56db",   // Main brand color
  secondaryColor: "#0e2b5c", // Secondary brand color
  logoPath: "assets/logo.png",
  
  // Pricing model (adjust to your rates)
  pricingModel: {
    asphalt: { base: 3.5, range: 1.5 },
    metal: { base: 7.0, range: 2.5 },
    tile: { base: 10.0, range: 3.0 },
    slate: { base: 15.0, range: 5.0 },
    flat: { base: 5.0, range: 2.0 }
  },
  
  // Condition multipliers
  conditionMultipliers: {
    good: 0.9,
    average: 1.0,
    poor: 1.2,
    replace: 1.5
  }
};