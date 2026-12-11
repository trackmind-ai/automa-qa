## Shopping cart

| ID | Type | Scenario | Steps | Expected |
|----|------|----------|-------|----------|
| CART_001 | Positive | Add one item | Open an item page; click Add to cart | The cart badge shows 1 |
| CART_002 | Positive | Remove an item | Open the cart; click Remove on the item | The cart is empty and shows "Your cart is empty" |
| CART_003 | Boundary | Quantity of 0 | Open the cart; set quantity to 0 | The item is removed or the field is rejected |

## Checkout

| ID | Type | Scenario | Steps | Expected |
|----|------|----------|-------|----------|
| CHK_001 | Positive | Pay with a test card | Open checkout; enter the test card 4242 4242 4242 4242; click Pay | The order confirmation page opens |
