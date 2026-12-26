# fuzzer.cz

Publishes the landing page https://fuzzer.cz. Nothing is edited here: the workflow checks out
[matejstolarik/eventapp](https://github.com/matejstolarik/eventapp), runs `landing/build.py` there and deploys the result.

After a change of the page or of `docs/legal/` in eventapp, it is published by the daily run, or at once with:

    gh workflow run deploy.yml -R matejstolarik/fuzzer-web

GitHub may turn the daily run off after 60 days without activity in this repository (Actions -> Deploy -> Enable workflow).
