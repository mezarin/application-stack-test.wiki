This sample shows how to customize the default Open Liberty Stack to meet your Java and/or Open Liberty version requirements.


## Procedure

### Build A Custom Open Liberty Application Stack Base Image

1. Clone the Open Liberty Application Stack repository.

```
git clone https://github.com/OpenLiberty/application-stack.git
```
```
cd application-stack
```

2. Setup to persist your customization.

There are different ways to persist your customization and artifacts associated with it. Here we explore the option of persisting the customized Open Liberty application stack into a branch off of your cloned Open Liberty application stack main branch. Furthermore, we explore persisting custom application stack artifacts in a git release.

- Create a branch.

```
git checkout -b custom-stack-ol200011-java14
```

3. Customize the Open Liberty application stack base image.

- Review build.sh.
The default values provided provided by the defined customization arguments may already match your target values. 

Customization arguments:


**OL_RUNTIME_VERSION**: The custom open liberty version you intend to use.

**BASE_OS_IMAGE**: The custom adoptopenjdk **UBI** image you intend to use as base to build your custom Open Liberty application stack image. Adoptopenjdk **UBI** images can be found [here](https://hub.docker.com/u/adoptopenjdk).

**OL_UBI_IMAGE**: The custom **UBI** Open Liberty image matching your choice of Open Liberty driver and Java versions. This image is used for outer loop application deployment. Open Liberty images can be found [here](https://hub.docker.com/r/openliberty/open-liberty).

**STACK_IMAGE**: The custom Open Liberty base image name you will be creating next. This image is used for outer loop application deployment.

**DEVFILE_DOCKERFILE_LOC**: The remote URL path where outer-loop Dockerfile will be persisted. This location is used for outer loop application deployment within devfile.yaml.


Note: For the purpose of this example, the outer loop Dockerfile will be persisted into a repository release. Therefore, the value of DEVFILE_DOCKERFILE_LOC will look like this: https://<your-git-repo-path>/application-stack/releases/download/custom-ol200011-java14/Dockerfile

- Run build.sh.

The build.sh script will produce a set of artifacts with your customization located in a directory called: **generated**.

Note: You may choose to persist your target values by updating the build.sh script itself or pass your target values directly to the script.

**Examples:**

- Using customization arguments:

```
BASE_OS_IMAGE=adoptopenjdk/openjdk14-openj9:ubi \
OL_RUNTIME_VERSION=20.0.0.11 \
OL_UBI_IMAGE=openliberty/open-liberty:20.0.0.11-kernel-slim-java11-openj9-ubi \
STACK_IMAGE=myrepo/image:tag \
DEVFILE_DOCKERFILE_LOC=https://<your-git-repo-path>/application-stack/releases/download/custom-ol200011-java14/Dockerfile \
./build.sh
```

- Updating default values in build.sh:

```
vi build.sh
```
```
...
BASE_OS_IMAGE="${BASE_OS_IMAGE:-adoptopenjdk/openjdk14-openj9:ubi}"
OL_RUNTIME_VERSION="${OL_RUNTIME_VERSION:-20.0.0.11}"
OL_UBI_IMAGE="${OL_UBI_IMAGE:-openliberty/open-liberty:20.0.0.11-kernel-slim-java11-openj9-ubi}"
STACK_IMAGE="${STACK_IMAGE:-myrepo/image:tag}"
DEVFILE_DOCKERFILE_LOC="${DEVFILE_DOCKERFILE_LOC:-https://<your-git-repo-path>/application-stack/releases/download/custom-ol200011-java14/Dockerfile}"
...
```
```
./build.sh
```

4. Build your customized Open Liberty application stack base image.

```
cd stackimage
```
```
cp ../generated/stackimage-Dockerfile Dockerfile
```
```
docker build -t myrepo/image:tag .
```

**Where:**
`myrepo/image:tag` is the java Open Liberty stack image name (STACK_IMAGE) you chose during artifact customization.


5. Push your custom OpenLiberty application stack image to an accessible repository.

```
docker push myrepo/image:tag
```

6. Persist your customized Open Liberty application stack.

- Add, commit, and push the updates to the branch created for this customization.
  
Example:

```
git add .
git commit -m 'Customized OL Stack using Java 14 with OpenJ9 and OpenLiberty 20.0.0.11'
git push
```

- Create a git release (i.e. custom-ol200011-java14) and add the following assets:

`../generated/Dockerfile (i.e. https://<your-git-repo-path>/application-stack/releases/download/custom-ol200011-java14/Dockerfile)`.

`../generated/devfile.yaml (i.e. https://<your-git-repo-path>/application-stack/releases/download/custom-ol200011-java14/devfile.yaml)`.

Note that the **generated** directory is ignored and was not copied to your remote branch.

A customized Open Liberty application stack sample branch can be found [here](https://github.com/mezarin/application-stack/tree/custom-stack-ol200011-java14).

### Deploy Your Application

The following steps show how to deploy your application using the Open Liberty application stack that you just customized.

1. Login to your Kubernetes cluster.

```
oc login https://<your_cluster_hostname> -u <username> -p <password>
```

2. Deploy your application for inner loop development.

- Clone your application repository. For this example, we will use the Open Liberty application sack intro located [here](https://github.com/OpenLiberty/application-stack-intro)

```
git clone https://github.com/OpenLiberty/application-stack-intro.git
```
```
cd application-stack-intro
```

- Consider whether or not to update or replace your pom.xml's `<maven.compiler.target>` and `<maven.compiler.source>` entries.
 
For the purpose of this documentation, we used java 14 and the application's pom.xml defines a maven-compiler-plugin version greater than 3.6; therefore, we can replace the maven compiler target and source entries with:

```
<maven.compiler.release>14</maven.compiler.release>
```

- Remove the existing devfile manifest. It will be replaced with the custom devfile when the new component is created next.

```
rm devfile.yaml
```

- Create a component using the custom application-stack/devfile.yaml.

```
odo create customizationSample --devfile https://<your-git-repo-path>/application-stack/releases/download/custom-ol200011-java14/devfile.yaml
```

- Push of the application onto the cluster.

```
odo push 
```

3. Validate that the application was deployed successfully. 

```
oc get route -l app.kubernetes.io/instance=customizationsample

Sample output:

NAME                      HOST/PORT                                                     PATH   SERVICES              PORT   TERMINATION   WILDCARD
ep1-customizationsample   ep1-customizationsample-custom.apps.xxxxxxx.yy.zzz.aaa.com   /      customizationsample   9080                 None

```

Open a browser using the shown HOST/PORT: `http://ep1-customizationsample-custom.apps.xxxxxxx.yy.zzz.aaa.com/`. 
You should see a welcome page with the heading:

`Welcome to your Open Liberty Microservice built with Odo`
