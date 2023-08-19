All functions provided by KtUniversalis are provided by the `KtUniversalis` Object.

As KtUniversalis is built on top of Coroutines, functions must be called from another suspendible function or a coroutine:

```kotlin
import cloud.drakon.ktuniversalis.KtUniversalis
import kotlinx.coroutines.coroutineScope

suspend fun getCarrotPuddingPrices() = coroutineScope {
    return@coroutineScope KtUniversalis.getMarketBoardCurrentData("Europe", listOf(38264))
}
```

`KtUniversalis` can be used from Java by appending method names with `Async`. These return a `CompletableFuture` of the actual return class:
```java
import cloud.drakon.ktuniversalis.KtUniversalis;
import cloud.drakon.ktuniversalis.entities.CurrentlyShown;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.concurrent.ExecutionException;

public final class carrotPudding {
    final List<Integer> carrotPuddingItemId = new ArrayList<>(Collections.singletonList(38264));

    public CurrentlyShown carrotPuddingPrices() throws ExecutionException, InterruptedException {
        return KtUniversalis.getMarketBoardCurrentDataAsync("Europe", carrotPuddingItemId, null, null, null, null, null, null, null).get();
    }
}
```

For JavaScript, all KtUniversalis functions return a Promise of the actual return class:

```js
var ktuniversalis = require("ktuniversalis").cloud.drakon.ktuniversalis.KtUniversalis

let carrotPuddingPrices = ktuniversalis.getMarketBoardCurrentData("Europe", [38264])

console.log(await carrotPuddingPrices)
```

As the JavaScript version of `KtUniversalis` returns Kotlin types rather than JavaScript primitives, they must be converted:
```js
var ktuniversalis = require("ktuniversalis").cloud.drakon.ktuniversalis.KtUniversalis

let carrotPuddingPrices = await ktuniversalis.getMarketBoardCurrentData("Europe", [38264])

let carrotPuddingHistogram = ktuniversalis.toObject(carrotPuddingPrices.stackSizeHistogram) // To convert a Kotlin Map to a JavaScript Object
let carrotPuddingListings = carrotPuddingPrices.listings.toArray() // To convert a Kotlin ArrayList to a JavaScript Array
let carrotPuddingLastUploadTime = Number(carrotPuddingPrices.lastUploadTime.toString()) // To convert a Kotlin Long to a JavaScript Number. This is safe because the Long type is only used for timestamps.

console.log(carrotPuddingHistogram)
console.log(carrotPuddingListings)
console.log(carrotPuddingLastUploadTime)
```