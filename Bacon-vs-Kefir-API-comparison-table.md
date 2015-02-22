| Bacon | Kefir | Comments |
| ----- | ----- | -------- |
| `$.fn.asEventStream(eventName, [selector], [eventTransformer])` | `$.fn.asKefirStream(eventName, [selector], [eventTransformer])` | In Kefir this method avalible not in core but in separate lib [kefir-jquery](https://github.com/pozadi/kefir-jquery) |
| no alt., easy to do by yourself | `$.fn.asKefirProperty(eventName, [selector], getter)` | Also from kefir-jquery |
| `Bacon.fromPromise(promise [, abort])` | `Kefir.fromPromise(promise)` | No `abort` option in Kefir, and in Kefir the result is Property unlike Stream in Bacon |
| `Bacon.fromEventTarget(target, eventName [, eventTransformer])` | `Kefir.fromEvent(target, eventName [, eventTransformer])` |  |
| `Bacon.fromCallback(f [, args...])` | `Kefir.fromCallback(f)` | No `args` argument in Kefir |
| `Bacon.fromCallback(object, methodName [, args...])` | no alt., easy to do by yourself |  |
| `Bacon.fromNodeCallback(f [, args...])` | `Kefir.fromNodeCallback(f)` | No `args` argument in Kefir |
| `Bacon.fromNodeCallback(object, methodName [, args...])` | No alt., easy to do by yourself |  |
| `Bacon.fromPoll(interval, f)` | `Kefir.fromPoll(interval, f)` | In Kefir there no "Polling ends permanently when f returns Bacon.End" feature  |
| `Bacon.once(value)` | No alt., considered harmful, use `Kefir.constant(value)` instead |  |
| `Bacon.fromArray(values)` | No alt., considered harmful, try to use `Kefir.sequentially(0, values)` instead |  |
| `Bacon.interval(interval, value)` | `Kefir.interval(interval, value)` |  |
| `Bacon.sequentially(interval, values)` | `Kefir.sequentially(interval, values)` |  |
| `Bacon.repeatedly(interval, values)` | `Kefir.repeatedly(interval, values)` |  |
| `Bacon.repeat(fn)` | `Kefir.repeat(fn)` |  |
| `Bacon.never()` | `Kefir.never()` |  |
| `Bacon.later(delay, value)` | `Kefir.later(delay, value)` |  |
| `new Bacon.EventStream(subscribe)` | No alt., is `Kefir.fromBinder(subscribe)` a worthy alternative? |  |
| `property.changes()` | `property.changes()` |  |
| `property.toEventStream()` | No alt. |  |
| `new Bacon.Bus()` | `Kefir.bus()` | In Kefir there is `emit` method unlike `push` in Bacon |
| use bus | `Kefir.emitter()` |  |
| use bus | `Kefir.pool()` |  |
| `Bacon.fromBinder(subscribe)` | `Kefir.fromBinder(subscribe)` | In Kefir [emitter object](https://pozadi.github.io/kefir/#emitter-object) used unlike `sink` function in Bacon. In Kefir there is no feature "The sink function may return Bacon.noMore ..." |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
