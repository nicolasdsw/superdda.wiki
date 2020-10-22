[android-superdda-iupay](../../index.md) / [com.superddaiupay.cards](../index.md) / [CardParams](./index.md)

# CardParams

`class CardParams : `[`Serializable`](https://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html)

### Types

| Name | Summary |
|---|---|
| [LightBillFlagStatus](-light-bill-flag-status/index.md) | `enum class LightBillFlagStatus` |

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `CardParams()` |

### Properties

| Name | Summary |
|---|---|
| [barColor](bar-color.md) | `var barColor: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [cardColor](card-color.md) | `var cardColor: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [cardTitle](card-title.md) | `var cardTitle: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [cnpj](cnpj.md) | `var cnpj: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [creditCardText](credit-card-text.md) | `var creditCardText: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [dueDate](due-date.md) | `var dueDate: `[`Date`](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html)`?` |
| [featured](featured.md) | `var featured: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [imageHeight](image-height.md) | `var imageHeight: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`?` |
| [imageWidth](image-width.md) | `var imageWidth: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`?` |
| [isDue](is-due.md) | `var isDue: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isDueText](is-due-text.md) | `var isDueText: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [isFromMail](is-from-mail.md) | `var isFromMail: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isLocked](is-locked.md) | `var isLocked: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isPaid](is-paid.md) | `var isPaid: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [isUserAdded](is-user-added.md) | `var isUserAdded: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [lightBillFlagStatus](light-bill-flag-status.md) | `var lightBillFlagStatus: LightBillFlagStatus?` |
| [logo](logo.md) | `var logo: `[`Bitmap`](https://developer.android.com/reference/android/graphics/Bitmap.html)`?` |
| [onClickCard](on-click-card.md) | `var onClickCard: `[`OnClickListener`](https://developer.android.com/reference/android/view/View/OnClickListener.html)`?` |
| [text](text.md) | `var text: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [textColor](text-color.md) | `var textColor: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [type](type.md) | `var type: `[`CardType`](../-card-type/index.md)`?` |
| [value](value.md) | `var value: `[`Number`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-number/index.html)`?` |

### Companion Object Properties

| Name | Summary |
|---|---|
| [DUE_TEXT](-d-u-e_-t-e-x-t.md) | `const val DUE_TEXT: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [LOCKED_TEXT](-l-o-c-k-e-d_-t-e-x-t.md) | `const val LOCKED_TEXT: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

### Companion Object Functions

| Name | Summary |
|---|---|
| [bmwCard](bmw-card.md) | `fun bmwCard(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`CardParams`](./index.md) |
| [customCard](custom-card.md) | `fun customCard(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`CardParams`](./index.md) |
| [defaultCard](default-card.md) | `fun defaultCard(): `[`CardParams`](./index.md) |
| [embasaCard](embasa-card.md) | `fun embasaCard(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`CardParams`](./index.md) |
| [featuredCard](featured-card.md) | `fun featuredCard(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`CardParams`](./index.md) |
| [lightBillCard](light-bill-card.md) | `fun lightBillCard(): `[`CardParams`](./index.md) |
| [lockedCard](locked-card.md) | `fun lockedCard(): `[`CardParams`](./index.md) |
| [netflixCard](netflix-card.md) | `fun netflixCard(): `[`CardParams`](./index.md) |
| [rennerCard](renner-card.md) | `fun rennerCard(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): `[`CardParams`](./index.md) |
