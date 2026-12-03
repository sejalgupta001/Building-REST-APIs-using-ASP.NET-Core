# DTO + AutoMapper – Before vs After

Let's understand this with a simple example. We will see how the controller code looks before AutoMapper and after AutoMapper.

Our goal is to replace manual property mapping with `_mapper.Map()`.

## 1. Before – Without AutoMapper

Suppose we have a Product Entity and Product DTO.

Product.cs (Entity)

csharp

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}
```

ProductDto.cs

csharp

```csharp
public class ProductDto
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}
```

ProductsController.cs

csharp

```csharp
[HttpGet]
public async Task<IActionResult> GetProducts()
{
    var products = await _context.Products.ToListAsync();

    // Manually converting Entity into DTO
    var productDtos = products.Select(p => new ProductDto
    {
        Id = p.Id,
        Name = p.Name,
        Price = p.Price
    }).ToList();

    return Ok(productDtos);
}
```

POST – Without AutoMapper

csharp

```csharp
[HttpPost]
public async Task<IActionResult> CreateProduct(ProductDto dto)
{
    // Manually converting DTO into Entity
    var product = new Product
    {
        Name = dto.Name,
        Price = dto.Price
    };

    _context.Products.Add(product);
    await _context.SaveChangesAsync();

    return Ok(product);
}
```

Problem: We manually assign every property. If we have many entities and DTOs, this creates repetitive code.

## 2\. After – With AutoMapper

We keep the same Entity and DTO, but configure AutoMapper.

File 1: MappingProfile.cs

csharp

```csharp
using AutoMapper;

public class MappingProfile : Profile
{
    public MappingProfile()
    {
        // Entity → DTO
        CreateMap<Product, ProductDto>();

        // DTO → Entity
        CreateMap<ProductDto, Product>();
    }
}
```

File 2: Program.cs

Register AutoMapper:

csharp

```csharp
builder.Services.AddAutoMapper(
    typeof(MappingProfile).Assembly
);
```

File 3: ProductsController.cs

Inject `IMapper`:

csharp

```csharp
private readonly ApplicationDbContext _context;
private readonly IMapper _mapper;

public ProductsController(
    ApplicationDbContext context,
    IMapper mapper)
{
    _context = context;
    _mapper = mapper;
}
```

GET – With AutoMapper

csharp

```csharp
[HttpGet]
public async Task<IActionResult> GetProducts()
{
    var products = await _context.Products.ToListAsync();

    // Automatically converts Entity into DTO
    var productDtos = _mapper.Map<List<ProductDto>>(products);

    return Ok(productDtos);
}
```

POST – With AutoMapper

csharp

```csharp
[HttpPost]
public async Task<IActionResult> CreateProduct(ProductDto dto)
{
    // Automatically converts DTO into Entity
    var product = _mapper.Map<Product>(dto);

    _context.Products.Add(product);
    await _context.SaveChangesAsync();

    return Ok(product);
}
```

## 3\. Main difference – Remember this\!

| Without AutoMapper | With AutoMapper |
| --- | --- |
| `new ProductDto { ... }` | `_mapper.Map<ProductDto>(product)` |
| `new Product { ... }` | `_mapper.Map<Product>(dto)` |
| Manual property assignment | Automatic property mapping |
| Repetitive code | Less code |

## 4\. Simple understanding of the files

| File | Responsibility |
| --- | --- |
| Product.cs | Database Entity |
| ProductDto.cs | API data structure |
| MappingProfile.cs | Defines conversion rules |
| Program.cs | Registers AutoMapper |
| ProductsController.cs | Uses IMapper for conversion |

The entire concept in two lines:

Entity → DTO

`_mapper.Map<ProductDto>(product)`

DTO → Entity

`_mapper.Map<Product>(dto)`

Note: This example uses one DTO for simplicity. In a real CRUD application, you can create separate `ProductDto`, `CreateProductDto` and `UpdateProductDto` classes and configure separate mappings for each.

Remember: AutoMapper does not change how we save, update or delete data. It only removes the manual object-to-object conversion code.

Let's understand CreateMap() vs ReverseMap() in the simplest way.

## 1. CreateMap() – One-way mapping

csharp

```csharp
CreateMap<Product, ProductDto>();
```

This means:

Product (Entity)

CreateMap

ProductDto

Only Entity → DTO is configured.

Usage:

csharp

```csharp
var dto = _mapper.Map<ProductDto>(product);
```

## 2. ReverseMap() – Two-way mapping

csharp

```csharp
CreateMap<Product, ProductDto>().ReverseMap();
```

This means:

Product (Entity)

ReverseMap

ProductDto

Both Entity → DTO and DTO → Entity are configured.

Usage:

csharp

```csharp
// Entity → DTO
var dto = _mapper.Map<ProductDto>(product);

// DTO → Entity
var product = _mapper.Map<Product>(dto);
```

## 3. Before and after comparison

| CreateMap() | ReverseMap() |
| --- | --- |
| One direction | Both directions |
| `CreateMap<Product, ProductDto>()` | `CreateMap<Product, ProductDto>().ReverseMap()` |
| Entity → DTO | Entity ↔ DTO |

## 4. When to use which?

Use CreateMap() separately:

csharp

```csharp
CreateMap<Product, ProductDto>();
CreateMap<CreateProductDto, Product>();
CreateMap<UpdateProductDto, Product>();
```

When you have different DTOs for GET, POST and PUT.

Use ReverseMap():

csharp

```csharp
CreateMap<Product, ProductDto>().ReverseMap();
```

When you want simple two-way mapping between the same two classes.

Remember this- `CreateMap()` = One-way mapping.
- `ReverseMap()` = Adds the reverse direction to the mapping.

That's the main difference\!
