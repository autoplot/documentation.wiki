# org.das2.stream.MicrophoneStream
MicrophoneStream( <a href="https://docs.oracle.com/javase/9/docs/api/javax/sound/sampled/TargetDataLine.html">javax.sound.sampled.TargetDataLine</a> line, <a href="https://docs.oracle.com/javase/9/docs/api/javax/sound/sampled/AudioFileFormat/Type.html">javax.sound.sampled.AudioFileFormat.Type</a> targetType, <a href="https://docs.oracle.com/javase/9/docs/api/java/io/File.html">java.io.File</a> file )


***
<a name="main"></a>
# main
main( <a href="https://docs.oracle.com/javase/9/docs/api/java/lang/String.html">String</a> args ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
args - a java.lang.String[]

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=main&unscoped_q=main">[search for examples]</a>

***
<a name="run"></a>
# run
run(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Main working method.
	    You may be surprised that here, just 'AudioSystem.write()' is
	    called. But internally, it works like this: AudioSystem.write()
	    contains a loop that is trying to read from the passed
	    AudioInputStream. Since we have a special AudioInputStream
	    that gets its data from a TargetDataLine, reading from the
	    AudioInputStream leads to reading from the TargetDataLine. The
	    data read this way is then written to the passed File. Before
	    writing of audio data starts, a header is written according
	    to the desired audio file type. Reading continues untill no
	    more data can be read from the AudioInputStream. In our case,
	    this happens if no more data can be read from the TargetDataLine.
	    This, in turn, happens if the TargetDataLine is stopped or closed
	    (which implies stopping). (Also see the comment above.) Then,
	    the file is closed and 'AudioSystem.write()' returns.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=run&unscoped_q=run">[search for examples]</a>

***
<a name="start"></a>
# start
start(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Starts the recording.
	    To accomplish this, (i) the line is started and (ii) the
	    thread is started.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=start&unscoped_q=start">[search for examples]</a>

***
<a name="stopRecording"></a>
# stopRecording
stopRecording(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

Stops the recording.

	    Note that stopping the thread explicitely is not necessary. Once
	    no more data can be read from the TargetDataLine, no more data
	    be read from our AudioInputStream. And if there is no more
	    data from the AudioInputStream, the method 'AudioSystem.write()'
	    (called in 'run()' returns. Returning from 'AudioSystem.write()'
	    is followed by returning from 'run()', and thus, the thread
	    is terminated automatically.

	    It's not a good idea to call this method just 'stop()'
	    because stop() is a (deprecated) method of the class 'Thread'.
	    And we don't want to override this method.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=stopRecording&unscoped_q=stopRecording">[search for examples]</a>

