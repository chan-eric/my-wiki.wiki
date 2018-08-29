Setup dev for mac:

http://www.codingpedia.org/ama/how-to-prepare-the-macbook-pro-for-java-development-and-more/

api, model, domain, service, repo, business delegate layering


roll back to previous release in git

git reset --hard releasehash
git reset --soft HEAD@{1}


Setup - IntelliJ IDEA
Go to Tools → Configure Kotlin Plugin Updates → Build, Execution, Deployment → Build Tools → Gradle → Runner
Check the box, Delegate IDE build/run actions to gradle