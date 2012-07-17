*We appreciate the time and effort translating requires, and thank you for helping us bring a better content editing experience to more people.*

<h1>Translation Status</h1>
<table>
     <thead>
        <tr>
            <th>Name</th>
            <th>Filename</th>
            <th>Contributors</th>
            <th>Status</th>
        </tr>
    </thead>
<tbody>
    <tr>
        <td>English</td>
        <td>en.js</td>
        <td>
                                            <strong>Raptor</strong> <em>info@raptor-editor.com</em> <a href="http://www.raptor-editor.com/" title="Raptor">http://www.raptor-editor.com/</a>
                                    </td>
        <td>100%</td>
    </tr>
    <tr>
        <td>Français</td>
        <td>fr.js</td>
        <td>
                                            <strong>SebCorbin</strong> <em>seb.corbin@gmail.com</em> <a href="https://github.com/SebCorbin/" title="SebCorbin">https://github.com/SebCorbin/</a>
                                    </td>
        <td>93%</td>
    </tr>
    <tr>
        <td>简体中文</td>
        <td>zh_CN.js</td>
        <td>
                                            <strong>Raptor</strong> <em>info@raptor-editor.com</em> <a href="http://www.raptor-editor.com/" title="Raptor">http://www.raptor-editor.com/</a>
                                    </td>
        <td>15%</td>
    </tr>
    </tbody>
</table>

# Creating a New Translation

1. Download the [English translation file](https://github.com/PANmedia/Raptor/blob/master/src/plugins/i18n/locales/en.js).
2. Open the file in your favourite text editor. It will look something like this:
```JSON
registerLocale('en', 'English', {
    "A preview of your embedded object is displayed below.": "A preview of your embedded object is displayed below.",
    "Added link: {{link}}": "Added link: {{link}}",
    "All changes will be lost!": "All changes will be lost!",
    "Bold": "Bold"
    ...
});
```
3. Change `en` to the language code for the language you wish to translate Raptor into. We use similar locale codes to Java. To find the locale code suitable for your language, browse the [Java Supported Locale](http://docs.oracle.com/javase/1.5.0/docs/guide/intl/locale.doc.html) page.
4. Change `English` to the name of your language, in your language. For example, if translating Raptor in Simplified Chinese, `English` would be changed to `简体中文`.
![Translation drop down example](http://www.jquery-raptor.com/images/github-translation-example.jpg)
5. Begin translating. Notice that the English translation file consists of pairs of text, encapsulated with `"` and separated by `:`. The **left** item of each pair is the *lookup* key, and should not be modified. To translate Raptor, modify the **right** item for each pair. To use Simplified Chinese as an example again, the `"Bold": "Bold",` pair would be modified changed to `"Bold": "粗体",`.
6. Some pairs contain a word enclosed with double curly braces, for example: 
```JSON
"Added link: {{link}}": "Added link: {{link}}",
```
The `{{link}}` is a token that represents variable content that will be replaced by Raptor when it is time to display the given text. Be sure to include these tokens in your translated text.
7. Single quotes must be preceded by a backslash, for example: `'` should be `\'`.
8. When you are done translating, submit your translation to the Raptor team. You may do this either by forking the project, committing your translation and submitting a pull request, or by simply emailing your translation to the team. Send translations to: info@raptor-editor.com, with the subject line `(Language Name) Translation Submission`. Include your name and a URL you'd like your name to link to in the credits (optional).

# Updating an Existing Translation
1. Download the existing translation file for the language you wish to update. You can see a list of currently available translations here: [Currently available translations](https://github.com/PANmedia/Raptor/tree/master/src/plugins/i18n/locales).
2. Refer to steps 5-8 of **Creating a New Translation** (above) for information & tips on translating, and instructions for submitting your translation.

# Advanced: (Re)Generating a Locale File

If the locale file for the language you wish to translate Raptor into does not yet exist, you will need to create it. The following instructions assume you have PHP installed. Check the [PHP manual](http://php.net/manual/en/install.php) for instructions on install PHP.

1. [Fork Raptor Editor](https://github.com/PANmedia/Raptor/fork_select), and create a local version.
2. On your local machine, `cd` into Raptor's i18n plugin's folder:
```Bash
cd Raptor/src/plugins/i18n/
```
3. Run the `extractor.php` file, ensuring that at least the required options are provided:
```Bash
php extractor.php -b /location/of/Raptor/src/ -l LOCALE_IDENTIFIER -n LOCALE_NAME
```
Required options are outlined below. Note that the examples are for the Simplified Chinese translation file.

- `-b /home/username/Raptor/src/` Base directory. This is the full path to Raptor's `src` folder.
- `-l zh_CN` Locale name. This identifies the translation.
- `-n 简体中文` Locale native name. This is the name that will be displayed in the "Change Language" drop down.
- `-r/-m` Replace or merge an existing translation.