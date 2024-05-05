# JSystem Packaging Instructions

## Checking Resource Files
**Line endings** - In some cases, the line ending of some of the files may change in your local machine. This is especially important in the Linux bash scripts that may change to line ending from type LF to CRLF. One way to check it is by using some kind of an editor like notepad++ to check the lined endings. Another way is just to clone again the project (It is in the correct format in the Git repository).
Take a look at the .gitattribute file to get a full list of the files that have to have the LF end of line. 

**Sanpshot versions** - From obvious reasons, It is extremely important not to relaese JSystem with snapshot dependencies. Before starting the release process, go over the parent project and make sure that there are no dependencies that have a version with suffix SANPSHOT.

## Set version to release
In Eclipse, Create a new Maven run configuration for the _jsystem-parent_ project and set the goals to the following expression

````
versions:set versions:update-properties -DnewVersion=<new version>
````

The new version can be a released version, a beta version or an rc (release candidate) version. If you decide on rc version the format of the version should be x.x.xx-rc-x.
For more information about versioning, see [Maven project versioning page](http://docs.codehaus.org/display/MAVEN/ProjectVersions).

Execute the _clean install_ goals on the jsystem-parent folder 

__Important:__ Make sure that the version was updated in all the pom files by using a search method (Eclipse, Grep…). You would probably see that the archetypes were not updated correctly. The pom files that are usually not updated are in projects:

1. jsystem-archetypes
1. jsystem-so-archetype
1. jsystem-core-system-objects
1. jsystem-core-projects

__Important:__ Don’t forget to commit the changes!

## Create Annotated Git Tag
To create a tag for the version, open your operating system console or the Git Bash, cd to the JSystem folder and type the following command:
```
> git tag -a <version> -m "<Your comment>"
```
__Note:__ If other modules are dependant on this JSystem version (e.g. report server plugin), it is a good practice to tag them in the same way.

## Push Changes to the Remote Repository
To push all the changes, including the new tag that we have just created, execute the following commands from the console:

```
> git push
> git push origin <new tag name>
```

If you don’t have any other tags in your workspace you can push the master branch and the tag in one command:
```
> git push origin --tags
```


## Deploy Artifacts
### From Jenkins
To deploy the new artifacts, go to the Top-Q Jenkins server and run the nightly job _jsystem-release-git_.
Make sure that the job finished successfully and check that the artifacts are deployed in the Nexus.

__Notice:__ The nightly job will try to publish the artifacts to the snapshot directory. If you are releasing a release version this job will fail. Don’t be alarmed.

### Deploy manually

If there is a problem with the Jenkins server or, from some reason, you can not access it, you can deploy the artifacts manually. 

First make sure that your Maven settings.xml is updated with the Nexus user credentials:

````xml
<server>
	<id>topq</id>
	<username>*********</username>
	<password>*********</password>
</server>
````
Open the console and browse to the _jsystem-parent_ folder. Execute the following command
````
> mvn clean deploy -P dist -DskipTests=true
````

## Set Snapshot Version
Set the version in run configuration you created in the first section to a snapshot of a forwarded version :
````
versions:set versions:update-properties -DnewVersion=<new FORWARDED version>-SNAPSHOT
````

For example, if the last version was 6.0.00-rc-2 the forwarded version could be 6.0.00-rc-3 or 6.0.00.

__Important:__ Not all versions are changed correctly. Search for the version strings manually in all the pom files and change them.

Execute the clean install goals on the jsystem-parent folder 

Make sure that the version was updated in all the poms and commit the changes.


## Push Changes to the Remote Repository
Push the new version to the remote git repository
```
> git push
```

## Updating the release notes
Go over all the issues that are linked to the release and add them to the release notes.

## Updating JSystem Site
Login to the jsystem site and update the download page

## Updating the GitHub release
Create a new release in the GitHub site and upload the binaries