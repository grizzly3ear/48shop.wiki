### (Click on Product card.) --> Redirect to "Product Detail page" 
#### GET /product/{productId}
     Request: {
        -
     }
     Response: {
          ProductObject: {
                 productName: String,
                 productPrice: double,
                 description: String
          }  
     }

### Click on Product Category Name e.g. เสื้อผ้าและแฟชั่น --> Redirect to "Product Category page"
#### GET product/category/{categoryId}
     Request: {
          -
     }
     Response: {
          List<Product> which has a requested CategoryId. 
     }