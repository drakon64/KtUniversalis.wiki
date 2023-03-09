All functions provided by KtUniversalis are provided by the `KtUniversalisClient` Object. As it is an Object, it does not need to be instantiated.

As KtUniversalis is built on top of Coroutines, functions must be called from another suspendible function or a coroutine:

```kotlin
import cloud.drakon.ktuniversalis.KtUniversalisClient
import kotlinx.coroutines.async
import kotlinx.coroutines.runBlocking

fun getCarrotPuddingPrices() = runBlocking {
    val carrotPudding = arrayOf(38264).toIntArray()
    val carrotPuddingPrices = async { KtUniversalisClient.getMarketBoardCurrentData("Europe", carrotPudding) }

    return@runBlocking carrotPuddingPrices.await()
}

suspend fun suspendGetCarrotPuddingPrices() {
    val carrotPudding = arrayOf(38264).toIntArray()
    val carrotPuddingPrices = KtUniversalisClient.getMarketBoardCurrentData("Europe", carrotPudding)

    return carrotPuddingPrices
}
```

For Kotlin/JS and JavaScript, all KtUniversalisClient functions return a Promise of the actual return class:
```kotlin
fun getCarrotPuddingPrices() = GlobalScope.promise {
    val carrotPudding = arrayOf(38264).toIntArray()
    val carrotPuddingPrices = KtUniversalisClient.getMarketBoardCurrentData("Europe", carrotPudding)

    return@promise carrotPuddingPrices.await()
}
```

```js
function getCarrotPuddingPrices() {
    var carrotPudding = new Int32Array([38264]);
    var carrotPuddingPrices = KtUniversalisClient.getMarketBoardCurrentData("Europe", carrotPudding)

    return carrotPuddingPrices.await()
}
```