## Reglas generales
# Reglas de Programación - EliteSport

**EliteSport** sigue una arquitectura clara y consistente. Estas son las reglas OBLIGATORIAS que NADIE viola:

1. **Los controladores son coordinadores, no hacen lógica** - Solo reciben la request, piden datos, preparan `$viewData` y devuelven la vista
2. **Los modelos hablan con getters/setters** - Nunca acceso directo: `$product->getName()`, nunca `$product->name`
3. **La validación es responsabilidad de Form Requests** - NO en controladores
4. **Todas las vistas reciben `$viewData`** - Un array limpio que contiene lo que la vista necesita
5. **Tipos** - En variables, en retornos,funciones,etc
6. **Ejecuta `./vendor/bin/pint` antes de cada commit** - Si no lo haces, tu PR es rechazo automático

## Reglas para controladores
Los controladores **son simples**. Su trabajo es coordinar, NO hacer lógica de negocio.

### 1.1 Usa `$viewData` 

Prepara un array `$viewData` con todo lo que la vista necesita. De la siguiente manera.

**Mal:**
```php
public function index(): View {
    $products = Product::all();
    return view('product.index', ['products' => $products]);
}
```

**Bien:**
```php
public function index(): View {
    $viewData = [];
    $viewData['title'] = 'Home - Productos';
    $viewData['products'] = Product::all();
    
    return view('product.index')->with('viewData', $viewData);
}
```

**¿Por qué?** Porque la vista sabe que todo viene en `$viewData`.

---

### 1.2 No hagas validaciones en el controlador

La validación va en **Form Requests**. 

**Prohibido:**
```php
public function save(Request $request): RedirectResponse {
    $validated = $request->validate(['name' => 'required']);
    // ...
}
```

**Correcto:**
```php
public function save(SaveProductRequest $request): RedirectResponse {
    $validatedData = $request->validated();
    // Ya validado, usa $validatedData
}
```

---

### 1.3 Accede a modelos solo con getters

Nunca `$product->name`. Siempre `$product->getName()`.

**Mal:**
```php
$viewData['title'] = $product->name;  // Acceso directo = NO
```

**Bien:**
```php
$viewData['title'] = $product->getName();  // A través de getter
```

---
### 1.4 Siempre poner el tipado. Tanto en funciones y variables.

```php
public function index(): View { }
public function save(SaveProductRequest $request): RedirectResponse { }
public function show(int $id): View { }
```

**Nunca:**
```php
public function index() { }  //  Sin type
```

---

### 1.5 Usar `findOrFail()` para obtener por ID

Si el registro no existe, Laravel automáticamente devuelve 404.

```php
public function show(int $id): View {
    $product = Product::findOrFail($id);  // ← Si no existe = 404
}
```
## Reglas para Modelos

Los modelos son la representacion de nuestras tablas de la base de datos. A los cuales debemos acceder a través de getters y setters.

### 2.1 Getters y setters siempre, nunca acceso directo

**Prohibido:**
```php
$product->name = "Balón";
$name = $product->name;
```

**Correcto:**
```php
// GETTER
$name = $product->getName();

// SETTER
$product->setName("Balón");
```

**Estructura:**
```php
public function getName(): string 
{
    return $this->attributes['name'];
}

public function setName(string $name): void 
{
    $this->attributes['name'] = $name;
}

---

### 2.2 Define `$fillable` siempre

Especifica qué campos se pueden asignar en masa:

```php
class Product extends Model {
    protected $fillable = [
        'name',
        'description',
        'price',
        'stock',
        'image',
        'category',
    ];
}
```

**¿Por qué?** Porque si no lo haces, alguien puede inyectar datos que no quieres.

---

### 2.3 Documenta los atributos con comentarios para que srivan de guia para otros compañeros

```php
/**
 * ATTRIBUTES PRODUCT
 * $this->attributes['name']
 * $this->attributes['description']
 * $this->attributes['price']
 * $this->attributes['stock']
 * $this->attributes['image']
 * $this->attributes['category']
 */
class Product extends Model {
    // ...
}
---
### 2.4 Define relaciones como métodos públicos

```php
public function category(): BelongsTo {
    return $this->belongsTo(Category::class);
}

public function reviews(): HasMany {
    return $this->hasMany(Review::class);
}
```

---

### 2.5 Usa `$casts` para conversión de tipos

```php
class Product extends Model {
    protected $casts = [
        'price' => 'decimal:2',
        'active' => 'boolean',
        'created_at' => 'datetime',
    ];
}
```
---
## Reglas para las vistas

Las vistas es donde mostramos al usuario final. Todo viene en `$viewData`

### 3.1 Toda vista extiende de `layouts.app`

**Mal:**
```blade
<h1>Productos</h1>
<p>...</p>
```

**Bien:**
```blade
@extends('layouts.app')

@section('title', $viewData['title'])

@section('content')
    <h1>Productos</h1>
    <p>...</p>
@endsection
```

---

### 3.2 TODOS los archivos son `.blade.php`

**Incorrecto:**
- `products.html`
- `products.php`

**Correcto:**
- `products.blade.php`
---

### 3.3 Recibe datos EN `$viewData`

**Controlador:**
```php
$viewData = [];
$viewData['title'] = 'Home - Productos';
$viewData['products'] = Product::all();
return view('product.index')->with('viewData', $viewData);
```

**Vista:**
```blade
@extends('layouts.app')
@section('title', $viewData['title'])
@section('content')
    @foreach($viewData['products'] as $product)
        <p>{{ $product->getName() }}</p>
    @endforeach
@endsection
```

---

### 3.4 NUNCA abras/cierres PHP

**PROHIBIDO:**
```blade
<?php echo $product->getName(); ?>
<?php $name = 'Balón'; ?>
<?php foreach ($products as $p) { } ?>
```

**Usa Blade:**
```blade
{{ $product->getName() }}

@php $name = 'Balón'; @endphp

@foreach($viewData['products'] as $product)
    ...
@endforeach
```

---

### 3.5 Usa directivas Blade correctamente

| Necesitas | Directiva |
|---|---|
| Mostrar variable | `{{ $variable }}` |
| If/else | `@if, @else, @endif` |
| Bucle | `@foreach, @endforeach` |
| Bucle con vacío | `@forelse, @empty` |
| Incluir otra vista | `@include('viewName')` |

---

### 3.6 Nunca hagas lógica en vistas

**Incorrecto:**
```blade
@php
    $discounted = $product->getPrice() * 0.9;
    $total = $discounted + 10;
@endphp
```

**Correcto - Controlador prepara todo:**
```php
$viewData['total'] = $product->getPrice() * 0.9 + 10;
```

**En vista:**
```blade
<p>{{ $viewData['total'] }}</p>
```

---

### 3.7 Accede a modelos siempre con getters

**Correcto:**
```blade
<p>{{ $viewData['product']->getName() }}</p>
<p>{{ $viewData['product']->getPrice() }}</p>
```

**Incorrecto:**
```blade
<p>{{ $viewData['product']->name }}</p>        <!-- Acceso directo -->
<p>{{ $viewData['product']['name'] }}</p>      <!-- Array access -->
```
---

## Reglas para rutas
Las rutas mapean URLs a controladores. 

### 4.1 Toda ruta debe apuntar a controlador

**Prohibido:**
```php
Route::get('/products', function() {
    return view('products.index');
});
```

**Correcto:**
```php
 Route::get('/products', 'App\Http\Controllers\ProductController@index')->name('product.index');
```
---

### 4.2 Siempre nombra con `->name()`

```php
Route::get('/products', 'App\Http\Controllers\ProductController@index')->name('product.index');
Route::get('/products/create', 'App\Http\Controllers\ProductController@create')->name('product.create');
Route::post('/products/save', 'App\Http\Controllers\ProductController@save')->name('product.save');
Route::get('/products/{id}/edit', 'App\Http\Controllers\ProductController@edit')->name('product.edit');
Route::put('/products/{id}', 'App\Http\Controllers\ProductController@update')->name('product.update');
Route::delete('/products/{id}', 'App\Http\Controllers\ProductController@delete')->name('product.delete');
```

**En vista:**
```blade
<a href="{{ route('product.show', $product->getId()) }}">Ver</a>
```
---

### 4.3 Protege rutas con middleware

```php
Route::middleware('admin')->group(function () {
    //Product Admin
    Route::get('/products', 'App\Http\Controllers\ProductController@index')->name('product.index');
    Route::get('/products/create', 'App\Http\Controllers\ProductController@create')->name('product.create');
    Route::post('/products/save', 'App\Http\Controllers\ProductController@save')->name('product.save');
    Route::get('/products/{id}/edit', 'App\Http\Controllers\ProductController@edit')->name('product.edit');
    Route::put('/products/{id}', 'App\Http\Controllers\ProductController@update')->name('product.update');
    Route::delete('/products/{id}', 'App\Http\Controllers\ProductController@delete')->name('product.delete');
}
```
---

### 4.6 Organiza en `web.php`.

- **`web.php`** - Rutas que devuelven vistas

---

## 5️⃣ Form Requests (Validaciones)

La validación va en **Form Requests**, no en controladores.

### 5.1 Crea un Form Request para cada operación

```php
// app/Http/Requests/SaveProductRequest.php
class SaveProductRequest extends FormRequest {
    public function authorize(): bool {
        return true;
    }

    public function rules(): array {
        return [
            'name' => 'required|string|max:255',
            'description' => 'required|string',
            'price' => 'required|numeric|min:1',
            'stock' => 'required|integer|min:0',
            'image' => 'required|string|max:10000',
            'category' => 'required|string|in:futbol,gimnasio,voleibol',
        ];
    }
}
```

**En el controlador:**
```php
public function save(SaveProductRequest $request): RedirectResponse {
    $validatedData = $request->validated();
    // Ya validado, procesa aquí
}
```
---

## 6️⃣ Migrations (Base de Datos)

Las migraciones definen la estructura. Hazlas bien.

### 6.1 Nombra descriptivamente

```
2026_02_23_124152_create_products_table.php
2026_02_25_100000_add_status_to_products_table.php
```
---

### 6.2 Siempre `timestamps()`

```php
$table->timestamps();  // created_at y updated_at
```

---

## General Conventions

### 7.1 Namespaces correctos

```php
namespace App\Http\Controllers;
namespace App\Models;
namespace App\Http\Requests;
namespace App\Services;
```

---

### 7.2 Importa las clases que usas

```php
use App\Models\Product;
use Illuminate\Http\Request;
use Illuminate\View\View;
use Illuminate\Http\RedirectResponse;
```
---

### 7.3 Variables con nombres claros

**Mal:**
```php
$p = Product::all();
$u = User::find($id);
$t = $request->input('title');
```

**Bien:**
```php
$products = Product::all();
$user = User::find($id);
$title = $request->input('title');
```

---

### 7.4 Comenta código complejo

```php
// Obtener productos con precio > 100 y stock disponible
$expensiveProducts = Product::where('price', '>', 100)
    ->where('stock', '>', 0)
    ->get();
```

---

### 7.5 Ejecuta `./vendor/bin/pint` antes de cada commit

```bash
./vendor/bin/pint
git add .
git commit -m "Tu mensaje"
git push
```
---
## Checklist Antes de Commit

- [ ] Usé `$viewData` en controladores
- [ ] NO puse validación en controladores (Form Requests)
- [ ] Accedí a modelos SOLO con getters
- [ ] Métodos de controlador: `index`, `create`, `save`, `edit`, `update`, `delete`, `show`
- [ ] Type hints en TODO
- [ ] Vistas extienden `layouts.app`
- [ ] Vistas son `.blade.php`
- [ ] Vistas NO abren/cierran PHP
- [ ] Vistas usan getters de modelos
- [ ] Modelos tienen getters/setters
- [ ] Modelos tienen `getId()`
- [ ] Modelos tienen `$fillable`
- [ ] Modelos tienen PHPDoc de atributos
- [ ] Rutas apuntan a controladores (sin closures)
- [ ] Rutas tienen nombres
- [ ] Ejecuté `./vendor/bin/pint`

---

## Violaciones Automáticas (Rechazo Inmediato)

Si ves esto, rechaza el PR sin dudarlo:

1. Validación en controlador (debe estar en Form Request)
2. Acceso directo `$product->name` (debe ser `$product->getName()`)
3. Vista sin `@extends('layouts.app')`
4. Archivo vista que no sea `.blade.php`
5. PHP abierto/cerrado en vistas
6. Ruta con closure (sin controlador)
7. Ruta sin nombre
8. Modelo sin `$fillable`
9. Sin type hints
10. Echo en controladores

---
