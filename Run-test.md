To run tests the test environment has to be set up.
First, run Docker
Then type:
```bash
docker build . -t <something>
```
Then test environment is set up.
Then type:
```bash
docker run <something> test
```
This will show test results as normal.