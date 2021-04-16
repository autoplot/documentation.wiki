# org.das2.util.AboutUtilmethod for getting useful build and version information.
 TODO: Splash should call this to get version, not the other way around.
AboutUtil( )


***
<a name="getAboutHtml"></a>
# getAboutHtml
getAboutHtml(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return HTML code describing the release version, Java version, build time, etc.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=getAboutHtml&unscoped_q=getAboutHtml">[search for examples]</a>

***
<a name="getBuildInfos"></a>
# getBuildInfos
getBuildInfos(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/util/List.html">java.util.List</a>

searches class path for META-INF/build.txt, returns nice strings

### Returns:
one line per jar

<a href="https://github.com/autoplot/dev/search?q=getBuildInfos&unscoped_q=getBuildInfos">[search for examples]</a>

***
<a name="getJenkinsURL"></a>
# getJenkinsURL
getJenkinsURL(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

Identify the release by looking for build.jenkinsURL .  It's expected
 that the build script will insert build.tag into META-INF/build.txt

### Returns:
build URL, or "" if one is not found.

<a href="https://github.com/autoplot/dev/search?q=getJenkinsURL&unscoped_q=getJenkinsURL">[search for examples]</a>

***
<a name="getReleaseTag"></a>
# getReleaseTag
getReleaseTag( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/Class.html">java.lang.Class</a> clas ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

return the tag assigned to the class, but looking for "META-INF/build.txt" in the jar file.

### Parameters:
clas - a java.lang.Class

### Returns:
release tag or "(dev)" if the tag is not found.

<a href="https://github.com/autoplot/dev/search?q=getReleaseTag&unscoped_q=getReleaseTag">[search for examples]</a>

getReleaseTag(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a><br>
***
<a name="isJreVersionAtLeast"></a>
# isJreVersionAtLeast
isJreVersionAtLeast( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> neededVersion ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>

evaluate if the current JRE version is at least a given level.  This
 was introduced that

### Parameters:
neededVersion - the Java version, such as "1.8.0_102"

### Returns:
true if the JRE is at least the version, or if the JRE cannot be parsed.

<a href="https://github.com/autoplot/dev/search?q=isJreVersionAtLeast&unscoped_q=isJreVersionAtLeast">[search for examples]</a>

