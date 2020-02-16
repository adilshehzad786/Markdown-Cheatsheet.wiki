The Markdown converter is a script only 18 KB in size, and it has been on Version 1.0.1 since
December 17, 2004.
We can download it from the [Markdown](http://daringfireball.net)

# Runing the Markdown on Local Pc

The Perl script is not too complicated to use. Again, in our command-line interface, we run
Perl that takes two arguments: the path of the Markdown script that we just downloaded
and the path of the Markdown file that we want convert.
![!](https://github.com/adilshehzad786/Markdown-Cheatsheet-and-attractive-Readme.md-files/blob/master/perl-v.JPG)
`perl Markdown.pl markdown-file.md`

## Html Converter

Markdown will process the Markdown file; the resulting output after running the script is the
HTML code shown in the terminal.
To save this output, we redirect the standard output to an HTML file:

`perl Markdown.pl markdown-file.md > output-file.html`