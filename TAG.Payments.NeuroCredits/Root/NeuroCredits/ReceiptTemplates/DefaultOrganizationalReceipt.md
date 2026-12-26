Receipt
===========

The following information contains the receipt for the purchase of Neuro-Credits™. You will find a QR-encoded link below
with a reference to the signed purchase contract, for further information.

| General Information                                      ||
|:-----------------|----------------------------------------:|
| Purchase Date:   | {{Invoice.Created.ToShortDateString()}} |
{{

AddStringRow(Key,Value):=AddMarkdownRow(Key,MarkdownEncode(Value));

AddMarkdownRow(Key,Value):=
(
	if !empty(Value) then ]]| ((Key)): | ((Value)) |
[[;
);

AddValueRow(Key,Value,Currency,Bold):=
(
	if Value!=0 then 
	(
		if Bold then
			]]| **((Key))**: | **((Value)) ((MarkdownEncode(Currency) ))** |
[[
		else
			]]| ((Key)): | ((Value)) ((MarkdownEncode(Currency) )) |
[[
	)
);

if !empty(Invoice.Message) then AddMarkdownRow("Message",MarkdownEncode(Invoice.Message.Replace("\r\n","\n").Replace("\r","\n")).Replace("\n","<br/>"));

AddValueRow("Neuro-Credits™ purchased",Invoice.PurchaseAmount,Invoice.Currency,false);
AddValueRow("Installments",Invoice.NrInstallments,"",false);
AddValueRow("Price",Invoice.PurchasePrice,Invoice.Currency,true);
AddValueRow("Invoice fee",Invoice.InvoiceFee,Invoice.Currency,false);
AddValueRow("Period interest",Invoice.PeriodInterest,"%",false);
}}

| Information about Buyer                                                                                                                                           ||
|:---------------------|:--------------------------------------------------------------------------------------------------------------------------------------------|
| Name:                | {{MarkdownEncode(Invoice.OrganizationName)}}                                                                                                |
| Organization Number: | {{MarkdownEncode(Invoice.OrganizationNumber)}}                                                                                              |
| Address:             | {{MarkdownEncode(Invoice.OrganizationAddress)}}{{empty(Invoice.OrganizationAddress2)?"":", "+MarkdownEncode(Invoice.OrganizationAddress2)}} |
{{
AddStringRow("Area",Invoice.OrganizationArea);
AddStringRow("Postal Code",Invoice.OrganizationPostalCode);
AddStringRow("City",Invoice.OrganizationCity);
AddStringRow("Region",Invoice.OrganizationRegion);
AddStringRow("Country",Invoice.OrganizationCountry);
}}

| Personal reference at Buyer                                                                                               ||
|:-----------------|:--------------------------------------------------------------------------------------------------------|
| Name:            | {{MarkdownEncode(Invoice.PersonalName)}}                                                                |
| Personal Number: | {{MarkdownEncode(Invoice.PersonalNumber)}}                                                              |
| Department:      | {{MarkdownEncode(Invoice.Department)}}                                                                  |
| Role:            | {{MarkdownEncode(Invoice.Role)}}                                                                        |
| Address:         | {{MarkdownEncode(Invoice.Address)}}{{empty(Invoice.Address2)?"":", "+MarkdownEncode(Invoice.Address2)}} |
{{
AddStringRow("Area",Invoice.Area);
AddStringRow("Postal Code",Invoice.PostalCode);
AddStringRow("City",Invoice.City);
AddStringRow("Region",Invoice.Region);
AddStringRow("Country",Invoice.Country);
}}| JID:             | [{{MarkdownEncode(Invoice.Jid)}}](xmpp:{{UrlEncode(Invoice.Jid ?? "").Replace("%40","@")}})                               |
| Phone Number:    | [{{MarkdownEncode(Invoice.PhoneNumber)}}](tel:{{UrlEncode(Str(Invoice.PhoneNumber ?? "").Replace(" ","")).Replace("%2B","+")}}) |
| e-Mail Address:  | [{{MarkdownEncode(Invoice.EMail)}}](mailto:{{UrlEncode(Invoice.EMail ?? "").Replace("%40","@")}}) |

{{
if !empty(Invoice.NeuroCreditsContractId) then 
(
	]]```[[;
	Image:=QrEncode("nfeat:"+Invoice.NeuroCreditsContractId,"H",400);
	Encoded:=Encode(Image);
	]]((Encoded[1])):Purchase Contract, for Reference
((Base64Encode(Encoded[0]);))
```
[[
);
}}
