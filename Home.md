
For using the api, you must access the address http://localhost:8081/eurovariation/init/{init-date}/end/{end-date} after download their where init-date is the initial date to watch the quotation, and end-date is the other part of this interval.
The date format is YYYY-MM-DD.

For get the variation of euro, you need to inform the init-date param and end-date param, like this:
> http://localhost:8081/eurovariation/init/2016-11-13/end/2016-11-14

The api will access information about that days and will gone calculate the variation.
The calcule is like this: 
> Variation = end-date cotation / initial-date cotation - 1;

If api throws error, the message will be like this:
> {<br/>
>   "erro": "Text '2016-11-1a' could not be parsed at index 8",<br/>
>   "type": "DateTimeParseException"<br/>
> }<br/>

Else, api will response like this:
> {<br/>
>   "end-date": "2016-11-14",<br/>
>   "inital-date": "2016-11-13",<br/>
>   "variation": "0.007365481425494647"<br/>
> }<br/>




