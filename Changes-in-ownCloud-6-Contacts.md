### Import

The importing functionality has been simplified even more. In ownCloud 5 I tried to cramp all that was in ownCloud 4 into the very small space left in the settings area, which didn't turn up very well to say the least.
Now - if you have just one address book - you simply click on the ![Import](https://raw.github.com/owncloud/core/master/core/img/actions/upload.png) button, select the VCF file [*] to import, and off you go. If you have more than one address book, you will first have to select which one to import into.
The feedback during import has also improved vastly, with a progress bar that actually shows progress ;) and messages of how many contacts that have been imported.

[*] I mentioned VCF file in singular, because I've removed the option to import multiple files at one. It gave a cleaner UI, myself less code to maintain, plus it's sooo easy to combine multiple VCF files into one:

* Under *nix like environments (that includes OS X): `cat *.vcf > AllMyContacts.vcf`
* In a Windows command line (or whatever they call it): `for %f in (*.vcf) do type "%f" >> AllMyContacts.vcf`


## Merge

You can select X number of contacts to merge, and which contact to be the target for the merge.
This functionality is not very sophisticated: There is no undo, you cannot select single properties, any available properties that doesn't exist in the target will be added and it still doesn't work for photos. I hope to be able to add that before the release though.
Because of the beta like state, I have chosen to add an option not to remove the contacts that are not the target after a successful merge. I haven't experienced any disasters with it myself, though.