Scheduler IoW Notes

## Current Challenges

- build files (`implnet_{jobs,ops}_*.py`) are tracked in the repo, making a verbose git history and PRs more work to review
- multiple organizations have stored configurations in the repo, causing a higher burden on maintainers
- build is done with environment variables and multiple coupled components instead of one build script, making it more challenging to debug, test, and refactor 

## Current understanding for alignment
