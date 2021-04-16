# org.das2.util.filesystem.GitHubFileSystemGitHubFileSystem allows GitHub directories to be mounted directly, even 
 though it is not a conventional filesystem with files residing in folders.  
 For example, the file resource README.md found in 
 https://github.com/autoplot/scripts/ is downloaded from 
 https://github.com/autoplot/scripts/blob/master/README.md,
 with "blob/master/" added to the URL.  Likewise directory "demos" is found
 under "tree/master/".
 
 GitHub also introduced a new problem, where dates cannot be used for 
 evaluating file freshness.  ETags are now supported in WebFileSystem to 
 provide this functionality.
 
 Note, there's a strange interaction with Java and GitHub.com, where Java's
 caching prevents updates from appearing automatically.  See
 https://sourceforge.net/p/autoplot/bugs/2203/ .
***
<a name="createGitHubFileSystem"></a>
# createGitHubFileSystem
createGitHubFileSystem( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/GitHubFileSystem.html">org.das2.util.filesystem.GitHubFileSystem</a>

create GitLabs instance

### Parameters:
root - the root

### Returns:
the filesystem.

<a href="https://github.com/autoplot/dev/search?q=createGitHubFileSystem&unscoped_q=createGitHubFileSystem">[search for examples]</a>

createGitHubFileSystem( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> baseOffset ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/org/das2/util/filesystem/GitHubFileSystem.html">org.das2.util.filesystem.GitHubFileSystem</a><br>
***
<a name="getLocalRoot"></a>
# getLocalRoot
getLocalRoot( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a>

return the location within the file cache of this GitHub filesystem.
 TODO: There's something with branches that still needs work.  Also the constructor
 does not use this.

### Parameters:
root - a URI

### Returns:
the directory containing the resource.

<a href="https://github.com/autoplot/dev/search?q=getLocalRoot&unscoped_q=getLocalRoot">[search for examples]</a>

***
<a name="getURI"></a>
# getURI
getURI( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a>



### Parameters:
filename - a String

### Returns:
java.net.URI


<a href="https://github.com/autoplot/dev/search?q=getURI&unscoped_q=getURI">[search for examples]</a>

***
<a name="getURL"></a>
# getURL
getURL( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>

return the URL for the internal filename

### Parameters:
filename - internal filename

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>


<a href="https://github.com/autoplot/dev/search?q=getURL&unscoped_q=getURL">[search for examples]</a>

***
<a name="gitHubMapDir"></a>
# gitHubMapDir
gitHubMapDir( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>

github puts directories for each project under "tree/master".

### Parameters:
root - a URI
<br>filename - a String

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>


<a href="https://github.com/autoplot/dev/search?q=gitHubMapDir&unscoped_q=gitHubMapDir">[search for examples]</a>

***
<a name="gitHubMapFile"></a>
# gitHubMapFile
gitHubMapFile( <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URI.html">java.net.URI</a> root, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> filename ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/net/URL.html">java.net.URL</a>

github puts directories for each project under "raw/master".

### Parameters:
root - a URI
<br>filename - a String

### Returns:
Translate:<pre>%{code
 https://abbith.physics.uiowa.edu/jbf/myawesomepublicproject/blob/24dff04b9bcb275d8bfd85b38e0e8b039b21d655/sayAwesome.jy to <br>
 https://abbith.physics.uiowa.edu/jbf/myawesomepublicproject/raw/24dff04b9bcb275d8bfd85b38e0e8b039b21d655/sayAwesome.jy
 https://github.com/autoplot/app/raw/master/Autoplot/src/resources/badge_ok.png
 https://github.com/autoplot/app/raw/master/Autoplot/src/resources/badge_ok.png
 https://jfaden.net/git/jbfaden/public/blob/master/u/jeremy/2019/20191023/updates.jy
 }
 </pre>

<a href="https://github.com/autoplot/dev/search?q=gitHubMapFile&unscoped_q=gitHubMapFile">[search for examples]</a>

***
<a name="isGithubFileSystem"></a>
# isGithubFileSystem
isGithubFileSystem( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> h, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> path ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

one place that lists the GitHub (GitLab) filesystems.

### Parameters:
h - the host,
<br>path - a String

### Returns:
null if it is not a GitHub filesystem, or the initial path otherwise

<a href="https://github.com/autoplot/dev/search?q=isGithubFileSystem&unscoped_q=isGithubFileSystem">[search for examples]</a>

***
<a name="listDirectory"></a>
# listDirectory
listDirectory( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> directory ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Parameters:
directory - a String

### Returns:
java.lang.String[]


<a href="https://github.com/autoplot/dev/search?q=listDirectory&unscoped_q=listDirectory">[search for examples]</a>

***
<a name="strjoin"></a>
# strjoin
strjoin( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> c, <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> delim, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> start, <a href="https://docs.oracle.com/javase/9/docs/api/int.html">int</a> end ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>

this will be replaced in Java 8.

### Parameters:
c - a java.lang.String[]
<br>delim - a String
<br>start - positive index, or negative from end.
<br>end - positive index, or negative from end.

### Returns:
a <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>


<a href="https://github.com/autoplot/dev/search?q=strjoin&unscoped_q=strjoin">[search for examples]</a>

***
<a name="toString"></a>
# toString
toString(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a>



### Returns:
java.lang.String


<a href="https://github.com/autoplot/dev/search?q=toString&unscoped_q=toString">[search for examples]</a>

