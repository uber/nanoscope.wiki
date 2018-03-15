Nanoscope is optimized to provide extremely low profiling overhead and complete instrumentation. When you use Nanoscope you can see an accurate picture of every single java method and framework in your app.

Nanoscope requires installing a custom ROM. By making this tradeoff, Nanoscope was designed in a way that only adds percentage points of overhead and can expose additional OS metadata. Nanoscope makes it easy to answer questions about local app builds such as the following:
* Why is my `ExpermentManager.isTreated()` call, which I execute thousands of times, always 20us slower than I expect?
* Why does it take so long to create instantiate a Dagger component when the components constructor is basically empty?
* Why are my text view’s being inflated slow?

## Comparisons

Lots of existing profilers exist. Why write a new one?

### Android Studio's Instrumentation
Android Studio's instrumentation is built in a way that minimizes its overhead when it isn't being used. This is a smart tradeoff since instrumentation code is shipped as a part of every single phone regardless of whether instrumentation is enabled.

However, when the instrumentation is enabled on an application it [prevents all JIT/AOT compiled code](https://github.com/uber/nanotracer-art/blob/666d121feca3fcf00ebf2f559ba99e0c8ceb6c64/runtime/instrumentation.h#L54) from running. Ie, your app runs using a line-by-line interpreter. This makes your app a couple times slower. In addition to this, for every single java method that is instrumented 100s of C++ lines are executed. The overall effect: your application runs an order of magnitude slower when using the instrumentation that is built into AOSP.

_This makes Android Studio's instrumentation unsuitable for answering the questions posted at the top of this page._

### Sampling

For example ... Profilo has better performance. But still suffers from this issue when used to locally analyze a single application trace.

### Application Layer Instrumention


