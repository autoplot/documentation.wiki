# org.autoplot.dom.OptionsPrefsControllerlisten to an Options class and manage storage and retrieval from persistent
 storage.
OptionsPrefsController( <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/ApplicationModel.html">org.autoplot.ApplicationModel</a> model, <a href="https://docs.oracle.com/javase/9/docs/api/org/autoplot/dom/Options.html">org.autoplot.dom.Options</a> options )
create a new controller with preferences for the options class.

***
<a name="PROP_LOADPERSISTENTPREFERENCES"></a>
# PROP_LOADPERSISTENTPREFERENCES



***
<a name="copyOptionsToPersistentPreferences"></a>
# copyOptionsToPersistentPreferences
copyOptionsToPersistentPreferences(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

write the current options out to persistent preferences, so that they will
 be used next session.  Note the persistent preferences is a Java Preference
 stored in ~/.java/... but it is being migrated to
 AUTOPLOT_DATA/config/options.preferences.

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=copyOptionsToPersistentPreferences&unscoped_q=copyOptionsToPersistentPreferences">[search for examples]</a>

***
<a name="isLoadPersistentPreferences"></a>
# isLoadPersistentPreferences
isLoadPersistentPreferences(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a>



### Returns:
boolean


<a href="https://github.com/autoplot/dev/search?q=isLoadPersistentPreferences&unscoped_q=isLoadPersistentPreferences">[search for examples]</a>

***
<a name="loadPreferences"></a>
# loadPreferences
loadPreferences(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=loadPreferences&unscoped_q=loadPreferences">[search for examples]</a>

***
<a name="loadPreferencesWithEvents"></a>
# loadPreferencesWithEvents
loadPreferencesWithEvents(  ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>

load the preferences which persist between sessions into dom.options, 
 firing events as they are set.  Note for headless mode and non-application
 modes, this has no effect.

### Returns:
void (returns nothing)

### See Also:
<a href='#loadPreferences'>loadPreferences()</a> loadPreferences which does not fire events.<br>

<a href="https://github.com/autoplot/dev/search?q=loadPreferencesWithEvents&unscoped_q=loadPreferencesWithEvents">[search for examples]</a>

***
<a name="setLoadPersistentPreferences"></a>
# setLoadPersistentPreferences
setLoadPersistentPreferences( <a href="https://docs.oracle.com/javase/9/docs/api/boolean.html">boolean</a> loadPersistentPreferences ) &rarr; <a href="https://docs.oracle.com/javase/9/docs/api/void.html">void</a>



### Parameters:
loadPersistentPreferences - a boolean

### Returns:
void (returns nothing)


<a href="https://github.com/autoplot/dev/search?q=setLoadPersistentPreferences&unscoped_q=setLoadPersistentPreferences">[search for examples]</a>

