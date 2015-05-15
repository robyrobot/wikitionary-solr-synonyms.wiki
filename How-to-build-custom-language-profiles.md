# Build your own language profile
Building a custom language profile is done implementing the interface [ILanguageProfile](https://github.com/robyrobot/wikitionary-solr-synonyms/blob/master/src/main/java/com/s24/wiki/ILanguageProfile.java)

```Java
package com.s24.wiki;

import java.util.Iterator;

/**
 * Abstract language profile for parsing different language wiki markup
 * @author Roby
 *
 */
public interface ILanguageProfile {

	/**
	 * test if the page is a valid dictionary entry (noun, verb abjective, ...)
	 * Use this test to filter for Help wiki page and special page that not contains important data
	 * @param wikiText
	 * the wikitext of the page
	 * @param title
	 * title of the page. May be useful in some cases
	 * @return
	 */
	boolean isDictionaryPage(String wikiText, String title);
	
	/**
	 * test if the page described by the wikitext provided is valid for parsing grammar markup
	 * Use this test to filter for Help wiki page and special page that not contains important data
	 * @param wikiText
	 * the wikitext of the page to be validated
	 * @param title
	 * title of the page. May be useful in some cases
	 * @return
	 * true if and only if the page is valid 
	 */
	boolean isValidGrammarPage(String wikiText, String title);
	
	/**
	 * test if the page described by the wikitext provided is valid for parsing synonym markup
	 * @param wikiText
	 * the wikitext of the page to be validated
	 * @param title
	 * title of the page. May be useful in some cases
	 * @return
	 * true if and only if the page is valid
	 */
	boolean isValidSubwordPage(String wikiText, String title);
			
	/**
	 * returns an iterator over the subwords or synonyms extracted from the input wikitext
	 * @param wikiText
	 * wiki text of the page to be parsed
	 * @param title
	 * title of the page. May be useful in some cases
	 * @return
	 * a String iterator over the extracted items
	 */
	Iterator<String> getSubWordsIterator(String wikiText, String title);
	

	/**
	 * returns an iterator over the grammar item (eg: plurals) extracted from the input wikitext
	 * @param wikiText
	 * @param wikiText
	 * wiki text of the page to be parsed
	 * @param title
	 * title of the page. May be useful in some cases
	 * @return
	 * a String iterator over the extracted items
	 */
	Iterator<String> getGrammarIterator(String wikiText, String title);
	
	/**
	 * returns the language code
	 * @return
	 */
	String getLanguageCode();		
}
```
For example that a look at the italian language profile implementation [here](https://github.com/robyrobot/wikitionary-solr-synonyms/blob/master/src/main/java/com/s24/wiki/profile/LanguageProfile_it.java).

Once the class has been compiled or a jar has been made, simply add it to your classpath (e.g: via -cp flag) and run the parsing specify the fully qualified name of the language profile class.

```
$ java -jar target/wikitionary-solr-synonyms-0.0.1-SNAPSHOT-jar-with-dependencies.jar /tmp/my-dump.xml org.profile.myLanguageProfile
```

