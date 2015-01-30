# How to build GestureMatch

GestureMatch is based on the Play! Framework from Typesafe. This makes it extremely easy to build. 

1. Set up your Play environment following the instructions on the [Play website](https://www.playframework.com).
2. Fork GestureMatch to a local repository.
3. Run the project as per any Play project. (On Mac, invoke `activator` from command line in your local directory and then `run`)
4. At this point, your local GestureMatch server is listening for incoming clients at `ws://localhost:9000`.
5. You can immediately use the test simulator that comes with GestureMatch. Find it in `test/client` and launch `ws-client-text.html`.