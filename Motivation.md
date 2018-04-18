Nanoscope is optimized to provide extremely [low profiling overhead](https://github.com/uber/nanotracer-art/commit/27bf42b1769db638b952452bdfe52bf72dbac2f9) and complete instrumentation. When you use Nanoscope you can see an accurate picture of every single java method in your app and framework.

Nanoscope requires installing a custom ROM. By making this tradeoff, Nanoscope could be built in a way that only adds percentage points of overhead and exposes additional OS metadata. Nanoscope makes it easy to answer questions about local app builds such as the following:
1. Why is my `ExpermentManager.isTreated()` call, which I execute thousands of times a second, always 20us slower than I expect?
2. Why does it take so long to instantiate a Dagger component when the component's constructor is basically empty?
3. Why are my TextView’s being inflated slowly?

## Comparisons

Lots of existing profilers exist. **Why write a new one**? Because existing profilers don't allow us to quickly answer all of the the above questions when used during local development.

### Android Studio's Instrumentation
Android Studio's instrumentation is built in a way that minimizes its overhead when it isn't being used. This is a smart tradeoff since instrumentation code is shipped as a part of every single phone regardless of whether the phones are ever used for debugging performance.

However, when the instrumentation is enabled on an application it [prevents all JIT/AOT compiled code](https://github.com/uber/nanotracer-art/blob/666d121feca3fcf00ebf2f559ba99e0c8ceb6c64/runtime/instrumentation.h#L54) from running. Ie, your app runs using a line-by-line interpreter. This makes your app a couple times slower. In addition to this, for every single java method that is instrumented hundreds of additional C++ lines are executed ([some example lines](https://github.com/uber/nanotracer-art/blob/666d121feca3fcf00ebf2f559ba99e0c8ceb6c64/runtime/trace.cc#L915)). The overall effect: your application runs an order of magnitude slower when using the instrumentation that is built into AOSP. You can see this in the following figure.

<p align="center"><img src="https://github.com/uber/nanoscope/blob/master/images/android_studio_comparison.gif?raw=true" alt="Android Studio comparison"/></p>

_This makes Android Studio's instrumentation unsuitable for answering the questions posted at the top of this page._

### Sampling
When running sampling, every single sample requires unwinding the stack frame. This means each sample takes O(STACK_DEPTH) time. This overhead isn't a big concern if you are sampling periodically. However, if you are trying to answer question (1) from the top of this document you would need to sample so frequently that you'll distort the behavior of your application and draw incorrect conclusions.

This sampling overhead is particularly noticeable if you are using the sampling that ships with Android Studio since the default Android stack unwinder eagerly does name lookups. A custom stack unwinder, like the one used in [Profilo](https://github.com/facebookincubator/profilo), can be a lot faster. But it still can't give you a complete picture when used to profile a single app run.

_This makes sampling approaches unsuitable for answering the questions posted at the top of this page when used during local development._

### Application Layer Instrumention
You could instrument your own method calls directly inside your app. If you wanted to do this in a scalable way you could write a bytecode transform that adds instrumentation into every single method within your app as a build step ([ex1](https://www.youtube.com/watch?v=zuEYi7AyDXc), [ex2](https://code.facebook.com/posts/747457662026706/performance-instrumentation-for-android-apps/)).

However, instrumentation that is built into your app can not instrument method calls within the Android frameworks since you have no way to modify the app frameworks. They aren't included as a part of your app's binary.

_This makes app layer instrumentation unsuitable for answering question (3) posted at the top of this page._