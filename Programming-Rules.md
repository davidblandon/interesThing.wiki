# General Rules for Controllers

* Single Responsibility: Each controller should focus on handling a specific aspect of the application, without becoming too complex.
* Thin Controllers: Keep the amount of logic within controllers minimal. Delegate business logic to services or models to maintain cleaner code.
* Validation: Handle request data validation at the beginning of controller methods or use Laravel's Form Request Validation for more complex scenarios.
* Resourceful Routing: Use Laravel's resourceful routing conventions wherever applicable to ensure consistency in route naming and controller methods.
* Clear Naming Conventions: Ensure method names clearly indicate their purpose, and keep route names consistent with these method names.
* Error Handling: Gracefully manage errors within the application and return appropriate HTTP status codes along with informative error messages.
* Use Translations: Employ translation files (lang) for any text output, which will make localization efforts easier in the future.
* Never echo directly in a controller.

## Example: UserController
Here’s how a UserController might look following the rules:

```
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\View\View;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Auth;

class UserController extends Controller
{
    /**
     * Display the user profile view.
     */
    public function profile(): View
    {
        $user = Auth::user();
        return view('user.profile', ['user' => $user]);
    }

    /**
     * Update the user's profile.
     */
    public function updateProfile(Request $request): RedirectResponse
    {
        $user = Auth::user();
        $validatedData = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|string|email|max:255|unique:users'
        ]);
        $user->update($validatedData);
        return redirect()->route('user.profile')->with('success', __('Profile updated successfully.'));
    }

    /**
     * Show the user's orders.
     */
    public function orders(): View
    {
        $user = Auth::user();
        $orders = $user->orders;
        return view('user.orders', ['orders' => $orders]);
    }
}
```

# General Rules for Models
* Single Responsibility: Each model should represent a single entity and handle logic related solely to that entity.
* Encapsulation: Use getters and setters for model properties to encapsulate the internal state.
* Validation: Centralize input validation either directly in the model or through dedicated request validation classes.
* Relations: Define relationships using Eloquent’s relationship methods (hasOne, hasMany, belongsTo).
* Business Logic: Business logic concerning data that affects a model should be contained within the model class or related service classes.
* Mass Assignment: Protect against mass-assignment vulnerabilities with $fillable or $guarded properties.
* Document Attributes: Include comments for each attribute of the model, detailing their purpose and use.
* Use of Accessors and Mutators: Implement Eloquent’s accessors and mutators to format or preprocess field values.
* Database Abstraction: Utilize Eloquent's query builder or relationship methods instead of raw SQL.

## Example: Revised Product Model
Here’s the Product model following these guidelines:

```
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasOne;
use Illuminate\Http\Request;

class Product extends Model
{
    /**
     * PRODUCT ATTRIBUTES
     * $this->attributes['id'] - int - contains the product primary key (id)
     * $this->attributes['name'] - string - contains the product name
     * $this->attributes['description'] - string - contains the product description
     * $this->attributes['price'] - int - contains the product price
     * $this->attributes['photo'] - string - contains the route of the product photo
     * $this->attributes['category'] - string - contains the product category
     * $this->attributes['auctioned'] - bool - check if the product is auctioned
     * $this->buyer- User - contains the buyer of the product
     * $this->seller - User - contains the seller of the product
     * $this->order- Order - contains the buyer of the product
     */
    protected $fillable = ['name', 'price', 'description', 'category', 'photo', 'sellerId'];

    public static function validate(Request $request): void
    {
        $request->validate([

            'name' => 'required',

            'description' => 'required',

            'price' => 'required',

            'category' => 'required',

            'photo' => 'required',

        ]);
    }

    public function buyer(): BelongsTo
    {
        return $this->belongsTo(User::class, 'buyerId');
    }

    public function getBuyer(): ?User
    {
        return $this->buyer;
    }

    public function setBuyerId(int $id): void
    {
        $this->attributes['buyerId'] = $id;
    }

    public function seller(): BelongsTo
    {
        return $this->belongsTo(User::class, 'sellerId');
    }

    public function getSeller(): User
    {
        return $this->seller;
    }

    public function order(): BelongsTo
    {
        return $this->belongsTo(Order::class, 'orderId');
    }

    public function getOrder(): Order
    {
        return $this->order;
    }

    public function setOrderId(int $id): void
    {
        $this->attributes['orderId'] = $id;
    }

    public function auction(): HasOne
    {
        return $this->hasOne(Auction::class, 'auctionId');
    }

    public function getId(): int
    {
        return $this->attributes['id'];
    }

    public function setId($id): void
    {
        $this->attributes['id'] = $id;
    }

    public function getName(): string
    {
        return $this->attributes['name'];
    }

    public function setName($name): void
    {
        $this->attributes['name'] = $name;
    }

    public function getPrice(): int
    {
        return $this->attributes['price'];
    }

    public function setPrice(int $price): void
    {
        $this->attributes['price'] = $price;
    }

    public function getDescription(): string
    {
        return $this->attributes['description'];
    }

    public function setDescription(string $description): void
    {
        $this->attributes['description'] = $description;
    }

    public function getPhoto(): string
    {
        return $this->attributes['photo'];
    }

    public function setPhoto($photo): void
    {
        $this->attributes['photo'] = $photo;
    }

    public function getCategory(): string
    {
        return $this->attributes['category'];
    }

    public function setCategory($category): void
    {
        $this->attributes['category'] = $category;
    }

    public function getAuctioned(): bool
    {
        return $this->attributes['auctioned'];
    }

    public function setAuctioned(bool $auctioned): void
    {
        $this->attributes['auctioned'] = $auctioned;
    }
}

```

# General Rules for Views
* Layout Extends: Always extend from a base layout to maintain consistent page structures and reduce redundancy across views.
* Section Definitions: Clearly define sections such as title, subtitle, and content within each view to structure the content logically.
* Use Blade Syntax: Maximize the use of Laravel's Blade templating syntax for conditionals, loops, and data output, ensuring clean and expressive code.
* Data Handling: Secure all data displayed in views by utilizing Blade's {{ }} syntax, which automatically escapes output to prevent XSS.
* UI Consistency: Maintain a consistent look and feel across the application by managing styles through external stylesheets and adhering to a design * system or guidelines.
* Error Handling: Handle potential null values or errors gracefully in views, providing user-friendly messages or alternative content.
* Organize Views by Feature: Place each view within a folder named after its corresponding controller or feature, using a descriptive filename that reflects its purpose (e.g., products/available.blade.php).
* Use Named Routes: Always use named routes instead of raw URLs to reference links or actions within views, which simplifies route management and modifications.
* Translation: Use lang to show any text on screen.
* Never use tags of php in any view

## Example: Revised Create Auction View
Here’s the Create Auction View following these guidelines:

```
@extends('layouts.app')
@section("title", $viewData["title"])
@section('content')
<div class="container">
  <div class="row justify-content-center">
    <div class="col-md-15">
      <div class="card" style="background-color: #F9DE96">
        <div class="card-header">{{ __('Auction.create_auction_title') }}</div>
        <div class="card-body">
          @if(session('success'))
          <div class="alert alert-success">
            {{ session('success') }}
          </div>
          @endif

          @if($errors->any())
          <ul id="errors" class="alert alert-danger list-unstyled">
            @foreach($errors->all() as $error)
            <li>{{ $error }}</li>
            @endforeach
          </ul>
          @endif

          <form method="POST" action="{{ route('auction.save') }}">
            @csrf
            <input type="date" class="form-control mb-2" placeholder="{{ __('Enter limit date') }}" name="limitDate" value="{{ old('limitDate') }}" />
            <select class="form-control mb-2" name="productId">
              <option value="">{{ __('Select product') }}</option>
              @foreach($viewData['userProducts'] as $product)
              <option value="{{ $product->getId() }}">{{ $product->getName() }}</option>
              @endforeach
            </select>
            <input type="submit" class="btn btn-primary" value="{{ __('Send') }}" style="background-color: #71A06C" />
          </form>
        </div>
      </div>
    </div>
  </div>
</div>
@endsection
```

# General Rules for Routes

* Named Routes: Always use named routes to simplify references in your views and controllers, making changes to URLs easier to manage.
* Controller Mapping: Ensure that each route is clearly mapped to a corresponding controller method.
* Simple and Clear URI: Use clear and descriptive URIs that intuitively suggest what the route does.
* Consistent Naming: Maintain consistent naming for routes and methods to enhance readability and ease of navigation within the codebase.
* Avoid Deep Nesting: Keep routes flat and avoid deeply nested routes to maintain simplicity and clarity.
* Parameter Naming: Use meaningful names for route parameters to indicate what is expected (e.g., {id}, {userId}).
* Direct Controller Binding: Directly bind controllers in the route definition when possible, ensuring straightforward linkage between routes and controller actions.

```
Route::get('/products/avaliable', 'App\Http\Controllers\ProductController@avaliable')->name('product.avaliable');
Route::get('/products/create', 'App\Http\Controllers\ProductController@create')->name('product.create');
Route::post('/products/save', 'App\Http\Controllers\ProductController@save')->name('product.save');
Route::get('/products/{id}', 'App\Http\Controllers\ProductController@show')->name('product.show');
```
