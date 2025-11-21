From time to time, Centra may get some experimental features. These could include entirely new functionality or a new solution/algorithm for an existing one.
On this page, you'll find all the experiments, including when they started and ended.

# Experiments

## Experimental Caching (`v0.3.0`-`v0.4.1`) 
This method was introduced in `v0.3.0`. It loads all files in the `CONTENT_DIR` into memory when Centra starts. All content is then served from memory instead of reading it from disk every time. This usually results in a speedup of up to `5x` according to my tests.
This experiment can be enabled with the `EXPERIMENTAL_CACHING` feature flag. Read more about [Environment Variables](https://github.com/cheetahbyte/centra/wiki/Environment-Variables)