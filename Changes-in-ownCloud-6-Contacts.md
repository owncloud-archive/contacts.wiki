### Import

The importing functionality has been simplified even more. In ownCloud 5 I tried to cramp all that was in ownCloud 4 into the very small space left in the settings area, which didn't turn up very well to say the least.
Now - if you have just one address book - you simply click on the ![Import](https://raw.github.com/owncloud/core/master/core/img/actions/upload.png) button, select the VCF file [*] to import, and off you go.
The feedback during import has also improved vastly, with a progress bar that actually show progress ;) and messages of how many contacts that have been imported.

[*] I mentioned VCF file in singular, because I've removed the option to import multiple files at one. It gave a cleaner UI, myself less code to maintain, plus it's sooo easy to combine multiple VCF files into one:

* Under *nix like environments (that includes OS X): `cat *.vcf > AllMyContacts.vcf`
* In a Windows command line (or whatever they call it): `for %f in (*.vcf) do type "%f" >> AllMyContacts.vcf`