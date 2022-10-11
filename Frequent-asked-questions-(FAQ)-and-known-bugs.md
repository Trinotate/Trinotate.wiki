- ### ERROR: TrinotateWeb: Graphical Interface for Navigating Trinotate Annotations and Expression Analyses
The error bellow commonly occurs because, to run **TrinotateWeb** you need a **light-weight webserver installed**. We recommend using [lighttpd](https://www.lighttpd.net/), which is free and easy to obtain for Linux and Mac. If the installation **lighttpd** does not solve the problem so you can try use the commands bellow:

| Error | Solution |
| --- | --- |
| Error encountered: install_driver(SQLite) failed: Can't locate DBD/SQLite.pm in @INC (you may need to install the DBD::SQLite module).... | `sudo cpan install DBD::SQLite module` |
| Error encountered: install_driver(SQLite) failed: Can't locate HTML/SQLite.pm in @INC (you may need to install the HTML::Template module).... | `sudo cpan install HTML::Template` |
| Can't locate XML/Simple.pm in @INC (you may need to install the XML::Simple module) (@INC contains:... | `sudo cpan install XML::Simple` |



