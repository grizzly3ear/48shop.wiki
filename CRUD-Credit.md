# Credit 
### GET /profile/{user_id}/creditcard
    request: {
            -
    }
    response: {
            CreditCard: []
    }

***

### POST /profile/{user_id}/creditcard
    request: {
            CreditCard: {
                     ...
            }
    }
    response: {
            OmiseToken: ...
    }