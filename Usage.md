All functions provided by KtUniversalis are provided by the `KtUniversalis` Object. As it is an Object, it does not need to be instantiated.

As KtUniversalis is built on top of Coroutines, functions must be called from another suspendible function or a coroutine:

```kotlin
import cloud.drakon.ktuniversalis.KtUniversalis

suspend fun suspendGetCarrotPuddingPrices() {
    return KtUniversalis.getMarketBoardCurrentData("Europe", listOf(38264))
}
```

For JavaScript, all KtUniversalis functions return a Promise of the actual return class:

```js
function getCarrotPuddingPrices() {
    let carrotPuddingPrices = KtUniversalisClient.getMarketBoardCurrentData("Europe", [38264])

    return await carrotPuddingPrices
}
```