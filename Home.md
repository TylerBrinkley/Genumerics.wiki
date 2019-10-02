## Interface

See [fuget](https://www.fuget.org/packages/Genumerics/1.0.1/lib/netcoreapp3.0/Genumerics.dll/Genumerics/Number) for exploring the interface.

## Expanding support for other numeric types
This can be done using the `Number.RegisterOperations` or `Number.RegisterOperationsProvider` methods. An example can be found in the [unit tests](https://github.com/TylerBrinkley/Genumerics/blob/master/src/Genumerics.Tests/NumberTests.cs#L40-L41) while adding support for a custom `IntWrapper` type as well as enums.

```c#
Number.RegisterOperations<IntWrapper, IntWrapperOperations>();
Number.RegisterOperationsProvider(t => t.IsEnum ? typeof(EnumNumericOperations<,,>).MakeGenericType(t, Enum.GetUnderlyingType(t), typeof(DefaultNumericOperations)) : null);
```