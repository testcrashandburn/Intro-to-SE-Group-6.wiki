Page dedicated for github CI and manual test case reviews

-----------------------------------------------------------------
1 - Testing the user database with buyer/seller distinction
-----------------------------------------------------------------
@pytest.mark.django_db 
def test_user_db():    
     
    print(Product.objects.all())
    testuser=CustomUser.objects.create(user_type="buyer")

    assert testuser.user_type=="buyer"
-----------------------------------------------------------------


-----------------------------------------------------------------
2 - Testing product creation database with example product
-----------------------------------------------------------------
@pytest.mark.django_db 
def test_product_db():    
     
    print(Product.objects.all())
    testuser=CustomUser.objects.create(user_type="buyer")
    testproduct = Product.objects.create( _productID = 3,
        _productName = "pytest",
        _productDescript = "test description",
        price = "0.04",
        quantity = "2",
        seller = testuser
    )
    assert testproduct._productID==3    
-----------------------------------------------------------------


-----------------------------------------------------------------
3 Testing transaction creation database with example transaction
-----------------------------------------------------------------
@pytest.mark.django_db 
def test_transaction_db():    
     

    testuser=CustomUser.objects.create(user_type="buyer")

    
    testproduct = Product.objects.create( _productID = 3,
        _productName = "pytest",
        _productDescript = "test description",
        price = "0.04",
        quantity = "2",
        seller = testuser
    )
    timezone.now()
    #d = datetime.datetime(2015, 10, 11, 23, 55, 59, 342380)
    testproduct = Transaction.objects.create( transactionID = 1,
        productInfo = testproduct,
        sellerInfo = testuser,
        #transactionTime = datetime.datetime(2015, 10, 11, 23, 55, 59, 342380)
        transactionTime = timezone.now()
    )
-----------------------------------------------------------------

-----------------------------------------------------------------
4  testing the home URL
-----------------------------------------------------------------
@pytest.mark.django_db
def test_index_url():
    path = "/"
    request = RequestFactory().get(path)
    response = index(request)
    assert response.status_code == 200

-----------------------------------------------------------------
5 testing the product URL
-----------------------------------------------------------------
def test_product_url():
    path = "/product"
    request = RequestFactory().get(path)
    response = HttpResponse(request)
    assert response.status_code == 200

-----------------------------------------------------------------
6  Testing the admin url
-----------------------------------------------------------------
def test_admin_url():
    path = "/admin"
    request = RequestFactory().get(path)
    response = HttpResponse(request)
    assert response.status_code == 200

-----------------------------------------------------------------
7 testing the signup url
-----------------------------------------------------------------
def test_signup_url():
    path = "/accounts/signup"
    request = RequestFactory().get(path)
    response = HttpResponse(request)
    assert response.status_code == 200

-----------------------------------------------------------------
8 testing the login url
-----------------------------------------------------------------
def test_login_url():
    path= "/accounts/login/"
    request = RequestFactory().get(path)
    response = HttpResponse(request)
    assert response.status_code == 200