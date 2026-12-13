# 14 Bevy Reflect Derive

> [!IMPORTANT]
>
> 在阅读本章之前，务必复习第11章。

## 14.1 derive(Reflect)

让我们正式来看看，`derive(Reflect)`这个过程宏到底做了些什么吧。

点开过程宏的实现，我们可以看到他只有这些代码，这个过程宏还接受三个特殊的属性，关于这些属性究竟都可以配置些什么选项，我们在前面第11章中提到过一些，至于其他的，读者可以查看[文档](https://docs.rs/bevy_reflect/latest/bevy_reflect/derive.Reflect.html)，这里就不再一一赘述了。

```rust
#[proc_macro_derive(Reflect, attributes(reflect, type_path, type_name))]
pub fn derive_reflect(input: TokenStream) -> TokenStream {
    let ast = parse_macro_input!(input as DeriveInput);
    match_reflect_impls(ast, ReflectImplSource::DeriveLocalType)
}
```

还记得我们说， `parse_macro_input!`是一个来自syn的宏，负责把`TokenStream`转换为一个`DeriveInput`。这里再帮读者简要回顾一下。

```rust
pub struct DeriveInput {
    pub attrs: Vec<Attribute>, // 附加在数据上的属性、文档等
    pub vis: Visibility, // 标识可见性，是pub 还是pub(crate)还是私有
    pub ident: Ident, // 标识符名字
    pub generics: Generics, // 泛型信息
    pub data: Data, // 主要数据，包含结构体/枚举/字段信息，
}

pub enum Data {
    Struct(DataStruct),
    Enum(DataEnum),
    Union(DataUnion),
}
```

让我们再来看看`match_reflect_impls`这个函数，这里的信息量有些多，让我们一点一点来研究一下这个主要的函数是如何工作的。

```rust
fn match_reflect_impls(ast: DeriveInput, source: ReflectImplSource) -> TokenStream {
    /// 第一个match块
    let derive_data = match ReflectDerive::from_input(
        &ast,
        ReflectProvenance {
            source,
            trait_: ReflectTraitToImpl::Reflect,
        },
    ) {
        Ok(data) => data,
        Err(err) => return err.into_compile_error().into(),
    };

    let assertions = impls::impl_assertions(&derive_data);
    
	/// 第二个match块
    let (reflect_impls, from_reflect_impl) = match derive_data {
        ReflectDerive::Struct(struct_data) | ReflectDerive::UnitStruct(struct_data) => (
            impls::impl_struct(&struct_data),
            if struct_data.meta().from_reflect().should_auto_derive() {
                Some(from_reflect::impl_struct(&struct_data))
            } else {
                None
            },
        ),
        ReflectDerive::TupleStruct(struct_data) => (
            impls::impl_tuple_struct(&struct_data),
            if struct_data.meta().from_reflect().should_auto_derive() {
                Some(from_reflect::impl_tuple_struct(&struct_data))
            } else {
                None
            },
        ),
        ReflectDerive::Enum(enum_data) => (
            impls::impl_enum(&enum_data),
            if enum_data.meta().from_reflect().should_auto_derive() {
                Some(from_reflect::impl_enum(&enum_data))
            } else {
                None
            },
        ),
        ReflectDerive::Opaque(meta) => (
            impls::impl_opaque(&meta),
            if meta.from_reflect().should_auto_derive() {
                Some(from_reflect::impl_opaque(&meta))
            } else {
                None
            },
        ),
    };

    TokenStream::from(quote! {
        const _: () = {
            #reflect_impls

            #from_reflect_impl

            #assertions
        };
    })
}

```

**整体来看，这个函数分为三个部分，分别的是第一个match块、第二个match块、最后的quote!部分。**

哪怕我们现在并不知道这些`impls`下的宏究竟都做了什么，但是对整个函数的工作流程，我们大致上也能够摸索清楚了。

第一个match块使用`ReflectDerive::from_input`将`DeriveInput`转换为了`ReflectDerive`类型，我们能够合理的猜测这是bevy_reflect内部使用的一种中间数据结构，用来存储一些反射数据信息。

 `let assertions = impls::impl_assertions(&derive_data);`这行代码看起来生成了一组断言，但是这些断言究竟是做什么的呢？我们目前还不得而知。

第二个match块`match derive_data`，使用第一个match块生成的`ReflectDerive`，根据其中的数据类型，分别调用了`impls::impl_struct`等，并且返回了`reflect_impls`和`from_reflect_impl`，后面这两个是两个新的`TokenStream`。因此第二个match块肯定才是核心的主战场，`impls`下的这些方法是真正生成反射相关的代码的核心。

最后，`quote!` 为我们把三组新的方法实现插入到了原来的代码中，即：`#reflect_impls` `#from_reflect_impl`、`#assertions`。

让我们一步步来更加深入的看看吧！首先是`ReflectDerive`，这究竟是一个什么样的数据结构呢？

## 14.2 ReflectDerive

点开源代码，`ReflectDerive`的组成实际上相当清楚，分别由表示`Struct`、`TupleStruct`、`UnitStruct`、`Enum`、`Opaque`的五种变体组成。

```rust
pub(crate) enum ReflectDerive<'a> {
    Struct(ReflectStruct<'a>),
    TupleStruct(ReflectStruct<'a>),
    UnitStruct(ReflectStruct<'a>),
    Enum(ReflectEnum<'a>),
    Opaque(ReflectMeta<'a>),
}
```

前面四种还好理解，但是`Opaque`是什么呢？

在第11章中我们提到过`Reflect`宏会自动实现很多的trait，这里我们再次回过头来看11章中的这些话。

> 当你给一个 `struct` 或 `enum` 打上 `#[derive(Reflect)]` 时，它不仅会自动实现 `Reflect` 和 `PartialReflect`，还会暗中为你自动实现另外几个底层反射`trait`。
>
> `Reflect`宏会根据你的类型形态，自动实现`Struct`、`TupleStruct`或 `Enum`。

而这另外几个底层反射trait，这正好对应了我们在`ReflectDerive`中看到的这些`ReflectStruct`。

也就是说，如果`match_reflect_impls`中的第一个match返回的是一个`Struct(ReflectStruct<'a>)`,那么第二个match块将会生成`Struct`这个trait的代码。

如果第一个match返回的是`Opaque(ReflectMeta<'a>)`,那么第二个match块将放弃实现 `Struct` 、 `TupleStruct` 或 `Enum` ，而这个开关，则由`#[reflect(opaque)]`这个属性来控制。

---

绕过`Opaque`这个小弯子，让我们以`ReflectStruct`和`ReflectEnum`为例子来看看这里面都有些什么吧。

```rust
pub(crate) struct ReflectStruct<'a> {
    /// 反射元数据
    meta: ReflectMeta<'a>,
    /// 序列化配置，还记得我们说序列化可以配置跳过某些字段吗，这些信息就在这里
    /// 为什么这个要独立出来不放入meta呢？因为枚举不能配置这个字段
    serialization_data: Option<SerializationDataDef>,
    /// 真正的字段
    fields: Vec<StructField<'a>>,
}

/// 这是一个统一的元数据存储结构
pub(crate) struct ReflectMeta<'a> {
    /// 为该类型注册的trait，例如#[reflect(PartialEq, Serialize, Deserialize, Default)]
    /// 这些设置就存储在这里
    /// 在11章中我们提到过，这是一种更方便的方式
    /// 把rust内置的trait注册到一个反射对象上，以方便我们调用这些trait中的方法（trait反射）
    attrs: ContainerAttributes,
    /// 类型的路径
    type_path: ReflectTypePath<'a>,
    /// 这是一个很有意思的选项，一个可选的，可以用来替换实际类型的远程类型
    remote_ty: Option<RemoteType<'a>>,
    /// 在 `bevy_reflect` 中缓存的路径.
    bevy_reflect_path: Path,
    #[cfg(feature = "reflect_documentation")]
    docs: crate::documentation::Documentation,
}

#[derive(Clone)]
pub(crate) struct StructField<'a> {
    /// 原始字段数据
    pub data: &'a Field,
    /// 字段的属性
    pub attrs: FieldAttributes,
    /// 字段的索引
    pub declaration_index: usize,
    /// 反射API中看到的此字段的索引。
    pub reflection_index: Option<usize>,
    #[cfg(feature = "reflect_documentation")]
    pub doc: crate::documentation::Documentation,
}
```

正如我们在之前猜测的那样，这是bevy_reflect内部使用的一种中间数据结构，用来存储一些反射数据信息，并且这些信息正是我们之前在第11章中介绍的用法中需要的。

至于枚举，大致上和`ReflectStruct`差不多，不过枚举不需要`serialization_data`这个字段。

```rust
pub(crate) struct ReflectEnum<'a> {
    meta: ReflectMeta<'a>,
    variants: Vec<EnumVariant<'a>>,
}
pub(crate) struct EnumVariant<'a> {
    /// 原始数据
    pub data: &'a Variant,
    /// 枚举的字段
    pub fields: EnumVariantFields<'a>,
    /// 字段的属性
    pub attrs: FieldAttributes,
    #[cfg(feature = "reflect_documentation")]
    pub doc: crate::documentation::Documentation,
}
```

OK！剩下的问题只有一个了，该如何从syn的`DeriveInput`来拼凑出这样一个结构体呢？

点开`from_input`的实现，让我们稍微省略一下某些过于繁琐和复杂的细节。

```rust
pub fn from_input(
    input: &'a DeriveInput,
    provenance: ReflectProvenance,
) -> Result<Self, syn::Error> {
    // 这正是ReflectMeta的attrs字段
    let mut container_attributes = ContainerAttributes::default();
    // 对应#[type_path = "..."]，对应结构体所在的crate的名字，如果设置了则会去这个crate里查找定义
    let mut custom_path: Option<Path> = None;
    // 对应#[type_name = "..."]，如果设定则相当于给结构体在反射API里重新起一个名字
    let mut custom_type_name: Option<Ident> = None;

    #[cfg(feature = "reflect_documentation")]
    let mut doc = crate::documentation::Documentation::default();

    // 第一步：先收拾那些宏属性，比如#[reflect(PartialEq)]

    for attribute in &input.attrs {
        match &attribute.meta {
            // 这些代码太多了就不都写在这里了，读者可以自行查看源代码
            // 如果是#[reflect(xxxx)]这样的指令
            // 则会被提取出来并解析存储到container_attributes中
   			// 如果是#[type_path = "..."]和#[type_name = "..."]
            // 则会被提取并替换掉上面两个变量
        }
    }
    // 第二步：生成ReflectMeta的type_path字段
    match (&mut custom_path, custom_type_name) {
        // 把type_name拼到custom_path里，让custom_path变成完整的路径
        // 例如my_game::components + Healt = my_game::components::Healt
        // 顺便检查一下，不能只有type_name而没有type_path，否则bevy将不知道去哪儿查找
    }
    let type_path = ReflectTypePath::Internal {
        ident: &input.ident,
        custom_path,
        generics: &input.generics,// 泛型信息
    };
    let meta = ReflectMeta::new(type_path, container_attributes);

    /// 默认情况下derive(Reflect)传入的是ReflectImplSource::DeriveLocalType
    // 因此这些代码不会触发
    if provenance.source == ReflectImplSource::ImplRemoteType
        && meta.type_path_attrs().should_auto_derive()
        && !meta.type_path().has_custom_path()
    {
        return Err(syn::Error::new(
            meta.type_path().span(),
            format!("a #[{TYPE_PATH_ATTRIBUTE_NAME} = \"...\"] attribute must be specified when using {provenance}"),
        ));
    }

    #[cfg(feature = "reflect_documentation")]
    let meta = meta.with_docs(doc);

    // 印证了我们所说的，如果有#[reflect(opaque)]，那么将会直接在此处返回
    if meta.attrs().is_opaque() {
        return Ok(Self::Opaque(meta));
    }

    // 又一次！这次是根据DeriveInput的data来进行分支处理
    match &input.data {
        Data::Struct(data) => {
            let fields = Self::collect_struct_fields(&data.fields)?;
            let serialization_data =
                SerializationDataDef::new(&fields, &meta.bevy_reflect_path)?;
            let reflect_struct = ReflectStruct {
                meta,
                serialization_data,
                fields,
            };

            match data.fields {
                Fields::Named(..) => Ok(Self::Struct(reflect_struct)),
                Fields::Unnamed(..) => Ok(Self::TupleStruct(reflect_struct)),
                Fields::Unit => Ok(Self::UnitStruct(reflect_struct)),
            }
        }
        Data::Enum(data) => {
            let variants = Self::collect_enum_variants(&data.variants)?;

            let reflect_enum = ReflectEnum { meta, variants };
            Ok(Self::Enum(reflect_enum))
        }
        Data::Union(..) => Err(syn::Error::new(
            input.span(),
            "reflection not supported for unions",
        )),
    }
}
```

这些代码的结构仍然很清晰，先对属性进行处理生成元数据信息，然后再根据syn的结果对不同的数据类型进行不同的处理。

唯一的问题是，我们从一开始就留到这里的`ReflectImplSource`到底是什么？他又有什么用呢？让我们再稍微前进一步。

其定义是一个这样的类型，注释写的很明白，这个枚举的作用是标记“宏是如何被调用的”。我们在`derive(Reflect)`中看到的是`ReflectImplSource::DeriveLocalType`，这正好印证了这些注释。

```rust
/// How the macro was invoked.
#[derive(Debug, Copy, Clone, PartialEq, Eq)]
pub(crate) enum ReflectImplSource {
    /// Using `impl_reflect!`.
    ImplRemoteType,
    /// Using `#[derive(...)]`.
    DeriveLocalType,
    /// Using `#[reflect_remote]`.
    RemoteReflect,
}
```

那么，前两种方法有什么区别呢？仔细看上面的代码我们就可以得出结论，使用`impl_reflect!`的时候，必须指定`#[type_path = "..."]`，多了这一项检查而已。

```rust
use bevy::prelude::Vec3;
impl_reflect!(
    #[reflect(PartialEq, Serialize, Deserialize, Default)]
    #[type_path = "bevy::prelude"]
    struct Vec3 {
        x: f32,
        y: f32,
        z: f32
    }
);
```

因此，当我们写这样的代码时，实际上这是在告诉bevy_reflect，**去为`bevy::prelude::Vec3`这个外部的结构体实现反射，并且这个结构体的样子是我定义的这个样。**而不再是给我定义的这个`Vec3`去实现反射。

为什么会这样？

因为`impl_reflect!`是一个函数式宏，他会吃掉`struct Vec3`的定义，但是`match_reflect_impls`里并没有重新把这个定义输出回去。当编译器重新找定义时，就会去找`bevy::prelude::Vec3`了。
