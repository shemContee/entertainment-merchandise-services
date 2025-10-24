# Entertainment Merchandise Services

A Clarity smart contract for managing entertainment merchandise operations from design to distribution. This handles the full product lifecycle including design coordination, manufacturing partnerships, inventory control, and order fulfillment.

Key capabilities include product creation with pricing and stock levels, order placement with automatic inventory deduction, manufacturer-controlled order status updates, and restocking functions. The contract links design owners with manufacturers and tracks all transactions with timestamps and status indicators.

Built using Clarity's map data structures for efficient product and order lookups. Manufacturers have permission to update order statuses and restock inventory, while any user can browse products and place orders. The system prevents overselling by validating stock availability before accepting orders.
