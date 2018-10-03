These are the TEI tags that are supported by the schema created for the Moravian Memoirs as a subset of the Moravian Lives project:

* Person `<persName>some name</persName>`<br />
* Place `<placeName>some place</placeName>`<br />
* Organization `<orgName>some group or organization</orgName>`<br />
* Date `<date>a day, date, or date range</date>`<br />
* Emotion `<name type="emotion">some described feeling</name>`<br />
* Event `<name type="event">some specific happening</name>`<br />
* Health `<name type="health">some described illness or wellness</name>`<br />
* Object `<name type="object">some identified thing</name>`<br />

Notes:
* Eventually, person and place names will be given unique identifiers. In order to help this process, please add the @ana attribute to your `<persName>`, and `<placeName>` tags. This is particularly helpful when you know the standard name of the person or place but the reference is by title, pronoun, or other oblique reference (e.g., Br, Sr, Mother, Home, etc.). Examples: <br />
`<persName ana="Nicolaus Zinzendorf">Br Zinzendorf</persName>`<br />
`<placeName ana="Bristol">my home</placeName>`


 