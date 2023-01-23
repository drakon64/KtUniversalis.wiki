All functions provided by KtUniversalis are provided by the `KtUniversalisClient` Object. As it is an Object, it does not need to be instantiated.

```kotlin
import cloud.drakon.ktuniversalis.KtUniversalisClient

val carrotPudding = arrayOf(38264).toIntArray()
val marketBoardCurrentData = async { KtUniversalisClient.getMarketBoardCurrentData("Europe", carrotPudding) }
```