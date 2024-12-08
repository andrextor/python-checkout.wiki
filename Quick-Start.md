Here’s a quick example to get you started with the library:

1.Configuration

Set up your Settings object with the necessary credentials:

```python
from checkout import Checkout

# Configuration
config = {
    "base_url": "https://example.placetopay.com/redirection/",
    "login": "your_login",
    "tranKey": "your_transaction_key",
    "timeout": 10,
    "headers": {"Accept": "application/json", 'Content-Type': 'application/json'},
}

checkout = Checkout(**config)
```

2.Create a Payment Request

```python
from messages.requests.redirect import RedirectRequest
from messages.responses.redirect import RedirectResponse

redirect_request = RedirectRequest(
    amount={"currency": "COP", "total": 10000},
    payment={"reference": "TEST123", "description": "Test Payment"}
)

# This request returns a `RedirectResponse` object containing the process URL.
response: RedirectResponse = checkout.request(redirect_request)

print("Redirect to:", response.process_url)
```

3.Query a Payment Request

```python
from messages.responses.information import RedirectInformation

# Query a session by request ID. Returns a `RedirectInformation` object.
query_response: RedirectInformation = checkout.query(123456)  # Replace with your request ID

print("Request Status:", query_response.status)
```

4.Reverse a Payment

```python
from messages.responses.reverse import ReverseResponse

# Reverse a transaction. Returns a `ReverseResponse` object.
reverse_response: ReverseResponse = checkout.reverse("internal_reference")

print("Reverse Status:", reverse_response.status)
```