### Benchmarking/Profiling Your Application

Benchmark your code, find execution time and memory consumption by the script using Cygnite profiler.

Create a block and start profiling -

     use Cygnite\Helpers\Profiler;
     Profiler::start('block1');

Start your profiler before your custom code and end the profiler where your code completes with same block key. 

For example-

### Stop Profiling

     use Cygnite\Helpers\Profiler;
     Profiler::end('block1');

### How to have multiple profiling block in same application ?

You can also have multiple block section to check each script execution time. But be sure you are closing correctly profiler block. 

For example-

     use Cygnite\Helpers\Profiler;

     Profiler::start('block1');
     Profiler::start('block2');
       ....................
       Your custom code goes here
       ....................
     Profiler::end('block2');
     Profiler::end('block1');
