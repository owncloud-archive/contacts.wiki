I'd love to have the ownCloud contacts within the voip phone. A perfect use case is to have the data on the Web, the android phone book and finally on the telephone.

Intergration could be done if the contacts app would offer a link, similar like the CardDAV link. The output should be an XML like the following example:

```
<SnomIPPhoneDirectory>
<Title>ownCloud Book</Title>
<Prompt>Prompt</Prompt>
<DirectoryEntry>
<Name>Max Mustermann</Name>
<Telephone>0049891234567</Telephone>
</DirectoryEntry>
<DirectoryEntry>
<Name>Erna Musterfrau</Name>
<Telephone>0301234567</Telephone>
</DirectoryEntry>
<DirectoryEntry>
<Name>John Dow</Name>
<Telephone>001234567890</Telephone>
</DirectoryEntry>
<DirectoryEntry>
</SnomIPPhoneDirectory>
```
The example shows the xml for snom, for Cisco voip phones it would be nearly equal, exept the inleading and end tag, this would be _CiscoIPPhoneDirectory_ instead of _SnomIPPhoneDirectory_ and culd be easy abbreviated.