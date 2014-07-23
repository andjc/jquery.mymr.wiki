h2. Add JS

The jQuery.mymr script has been developed to provide an easy way to improve web typography and typesetting for web pages written in the Myanmar script. The script requires jQuery. Many websites currently use jQuery, but if it is not in use add the core jQuery library:

<pre><code class="html"><script src="//ajax.googleapis.com/ajax/libs/jquery/1.8.2/jquery.min.js" ></script>
</code></pre>

But, if you are uncertain if jQuery is being used, the following code can be added to the website instead, to check for the presence of jQuery and insert it if required:

<pre><code class="html"><script>
if (!window.jQuery) {
    var jq = document.createElement('script'); jq.type = 'text/javascript';
    // Path to jquery.js file, eg. Google hosted version
    jq.src = '//ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js';
    document.getElementsByTagName('head')[0].appendChild(jq);
}
</script>
</code></pre>

Download "jquery.mymr.latest.min.js":https://raw.githubusercontent.com/andjc/jquery.mymr/master/min/jquery.mymr.latest.min.js

Upload script to server and add the following code to page , theme or template:

<pre><code class="html"><script type="text/javascript" src="/path/to/jquery.mymr.latest.min.js"></script></code></pre>

Next add rules to configure script, e.g:

<pre><code class="html"><script type="text/javascript">
    var olListType = "burmese-consonant";
</script>
</code></pre>

There are two variables @olListType@ and @ulListType@, to set the list types for ordered and unordered lists.

h3. Supported list types

Supported list types are:

- dash := en-dash is used as a list item marker
- myanmar := list item markers using Myanmar digits
- myanmar-parens := list item markers using Myanmar digits in parentheses
- myanmar-section := list item markers using Myanmar digits followed by a section marker
- shan := list item markers using Shan digits
- burmese-consonant := list item markers are Burmese consonants in alphabetic order.

Currently you can only specify a single list type.

h3. Limitations

Alternating nested lists support will be added before the 1.0 release.

Additional list types will be added. Add an "enhancement request":https://github.com/andjc/jquery.mymr/issues if the list types you require are not currently supported.

The following items are on the todo list:

# add support for nested alternating list types
# add support for reversed attribute  
# add support for start attribute  
# add support for counter() and counters() functions 

h2. Add CSS3 rules

https://github.com/andjc/jquery.mymr/blob/master/css/mymr.css

You will need to add the necessary CCS3 rules to your stylesheet for the list type you wish to use. E.g. to add Burmese alphabetic list item markers::

<pre><code class="css">@counter-style burmese-consonant {
    system: alphabetic;
    symbols: '\1000''\1001''\1002''\1003''\1004''\1005''\1006''\1007''\1008''\100A''\100B''\100C''\100D''\100E''\100F''\1010''\1011''\1012''\1013''\1014''\1015''\1016''\1017''\1018''\1019''\101A''\101B''\101C''\101D''\101E''\101F''\1020''\1021';
    /* symbols: က ခ ဂ ဃ င စ ဆ ဇ ဈ ည ဋ ဌ ဍ ဎ တ ထ ဒ ဓ န ပ ဖ ဗ ဘ မ ယ ရ လ ဝ သ ဟ ဠ အ; */
    prefix: "(";
    suffix: ") ";
}

ol {
    list-style: burmese-consonant;
}
</code></pre>

It is necessary that the value of the @list-style@ rule for the site matches the value used in the @olListType@ or @ulListType@ properties.

It may be necessary to style the generated list markers. Write rules for @ol li:before@, e.g.

<pre><code class="css">ol li:before {
    position: relative;
    float: left;
    left: -1.0em;
    width: 2em;
    text-align: right;
}
</code></pre>