All functions provided by KtUniversalis are provided by the `KtUniversalisClient` Object. As it is an Object, it does not need to be instantiated.

As KtUniversalis is built on top of Coroutines, functions must be called from another suspendible function or a coroutine:

```kotlin
import cloud.drakon.ktuniversalis.KtUniversalisClient

fun getCarrotPuddingPrices() = runBlocking {
    val carrotPuddingPrices = async { KtUniversalisClient.getMarketBoardCurrentData("Europe", arrayOf(38264).toIntArray()) }

    return carrotPuddingPrices.await()
}