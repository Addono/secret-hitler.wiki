Thanks for showing interest in contributing, any help is greatly appreciated!

Straight of the bat, any PRs which foreseeably introduce potentially a lot of long-term maintenance will not be merged - which for now seems infinite as upstream has shown [no interest](https://github.com/cozuya/secret-hitler/pull/1547). Currently, I - @Addono - am not using this actively, hence my time and willingness to resolve these issues is very limited. 

Guidelines on low-maintenance:
 - Where possible automate: Several bots and Github Actions are in place to automate work like publishing images to Docker Hub and updating master from upstream.
 - Do not touch upstream code: This hasn't been completely possible, but the goal is to avoid modifying any files which are also present in the upstream repository. Each file edit potentially leads to merge conflicts when pulling in changes from upstream, which will require to be solved manually.
 - Treat upstream functionality as black-box: Similar as last point, assume as little as possible from code in upstream. 

You can always open an issue to discuss improvements and how to go about them!