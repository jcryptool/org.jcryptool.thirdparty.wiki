On the example of an update to `releng/org.jcryptool.thirdparty.libraries.p2`, we demonstrate how to directly use updates made to the pom.xml from that project. To that end, we need to 

- 1) **Build** the modifications; as an example, we assume these lines as added: https://github.com/jcryptool/org.jcryptool.thirdparty/blob/a7c975ac1be978713b51a89db323834ba76d68e2/releng/org.jcryptool.thirdparty.libraries.p2/pom.xml#L29-L34 -- this introduces the google guava library from maven central.
- 2) **Publish** the new state locally
- 3) modify the **target platform** of JCrypTool to recognize the now locally hosted artifacts.

# 0) Setup

For completeness, these are the commands to get the thirdparty project from github:

```sh
git clone https://github.com/simlei/org.jcryptool.thirdparty
cd org.jcryptool.thirdparty
```

Now, do your modifications, e.g. the aforementioned changes w.r.t. Google guava.

# 1) Build

```sh
# assumed: cd org.jcryptool.thirdparty
./bin/build-all
```

The `build-all` program is a bash script. If you don't have bash (you are probably under Windows), you need to run the maven commands from that file manually.

# 2) Publish

```sh
# Hosting

For now, we "creatively use" this repository as a github pages binary hosting service to deliver built p2 sites, which is due to change soon. 

Changes you make are not automatically deployed on `git push`, though -- the `bin/publish-p2-*` scripts do that. `bin/publish-p2local-*` are safe as they use Maven Jetty for doing it through http://localhost/{site}

# Troubleshooting

- One could temporarily `mv ~/.m2 ~/.m2-stash` but it is not required.