Nanoscope is optimized to provide extremely low profiling overhead and complete instrumentation. When you use Nanoscope you can see an accurate picture of every single java method and framework in your app.

Nanoscope requires installing a custom ROM. By making this tradeoff, Nanoscope was designed in a way that only adds percentage points of overhead and can expose additional OS metadata. Nanoscope makes it easy to answer questions about local app builds such as the following:
* Why is my `ExpermentManager.isTreated()` call, which I execute thousands of times, always 20us slower than I expect?
* Why does it take so long to create instantiate a Dagger component when the components constructor is basically empty?
* Why are my text view’s being inflated slow?

## Comparisons

Lots of existing profilers exist. Why write a new one?

### AOSP Instrumentation

### Sampling

For example ... Profilo has better performance. But still suffers from this issue when used to locally analyze a single application trace.

### Application Layer Instrumenation


