[android-superdda-iupay](../../index.md) / [com.superddaiupay.payment_details](../index.md) / [PaymentDetailsParams](./index.md)

# PaymentDetailsParams

`class PaymentDetailsParams : `[`Serializable`](https://docs.oracle.com/javase/8/docs/api/java/io/Serializable.html)

### Types

| Name | Summary |
|---|---|
| [OnClickBack](-on-click-back/index.md) | `interface OnClickBack` |
| [OnConfirmPaymentSchedule](-on-confirm-payment-schedule/index.md) | `interface OnConfirmPaymentSchedule` |
| [PaymentDetailsType](-payment-details-type/index.md) | `enum class PaymentDetailsType` |

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `PaymentDetailsParams()` |

### Properties

| Name | Summary |
|---|---|
| [bankName](bank-name.md) | `var bankName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [barCode](bar-code.md) | `var barCode: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [baseColor](base-color.md) | `var baseColor: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [beneficiaryName](beneficiary-name.md) | `var beneficiaryName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [currentBalance](current-balance.md) | `var currentBalance: `[`Number`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-number/index.html)`?` |
| [dueDate](due-date.md) | `var dueDate: `[`Date`](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html)`?` |
| [onClickBack](on-click-back.md) | `var onClickBack: OnClickBack?` |
| [onConfirmPaymentSchedule](on-confirm-payment-schedule.md) | `var onConfirmPaymentSchedule: OnConfirmPaymentSchedule?` |
| [payerName](payer-name.md) | `var payerName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [payWithType](pay-with-type.md) | `var payWithType: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?` |
| [scheduledDueDate](scheduled-due-date.md) | `var scheduledDueDate: `[`Date`](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html)`?` |
| [type](type.md) | `var type: PaymentDetailsType` |
| [value](value.md) | `var value: `[`Number`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-number/index.html)`?` |

### Companion Object Functions

| Name | Summary |
|---|---|
| [example](example.md) | `fun example(): `[`PaymentDetailsParams`](./index.md) |
