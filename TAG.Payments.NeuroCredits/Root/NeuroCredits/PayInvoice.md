Title: Invoice {{Str(Nr).Replace("\r"," ").Replace("\n"," ")}}
Description: Allows a user to pay the invoice {{Str(Nr).Replace("\r"," ").Replace("\n"," ")}}.
Date: 2023-11-07
Author: Peter Waher
Javascript: Settings.js
Javascript: /Events.js
Javascript: /Checkout.js
CSS: PayInvoice.cssx
Cache-Control: max-age=0, no-cache, no-store
Parameter: Nr
Parameter: Key

========================================================================

Invoice {{
if empty(Key) or empty(Nr) then Forbidden("Access denied.");
Invoice:=select top 1 * from TAG.Payments.NeuroCredits.Data.Invoice where InvoiceNumber=Nr;
if !exists(Invoice) then Forbidden("Access denied.");
if Invoice.Key!=Key then Forbidden("Access denied.");
OneRow(s):=empty(s)?"":MarkdownEncode(s.Replace("\r\n","\n").Replace("\r","\n")).Replace("\n","<br/>");
DurationToString(D):=
(
	M:=[[D.Years,D.Months,D.Days,D.Hours,D.Minutes,D.Seconds],[
		TextUnit(D.Years,"year","years"),
		TextUnit(D.Months,"month","months"),
		TextUnit(D.Days,"day","days"),
		TextUnit(D.Hours,"hour","hours"),
		TextUnit(D.Minutes,"minute","minutes"),
		TextUnit(D.Seconds,"second","seconds")]]T;
	M:=[x in M: x[0]!=0];
	v:=[foreach x in M do x[0]+" "+x[1]];
	s:=concat(v,", ");
	k:=s.LastIndexOf(", ");
	if k>=0 then s:=s.Remove(k,2).Insert(k," and ");
	s
);
MarkdownEncode(Nr)}}
=================

<div id="SimpleInformation" style="display:block">

<p>
<span class="simpleName">
{{
if Invoice.IsOrganizational then 
	]]((MarkdownEncode(Invoice.OrganizationName) ))[[
else
	]]((MarkdownEncode(Invoice.PersonalName) ))[[;
}}
</span>
<br/>
<span class="dueDate">
{{
if Invoice.IsPaid then
	]]Invoice was paid ((Invoice.Paid.ToLongDateString() )).[[
else
	]]Due date: ((Invoice.DueDate.ToLongDateString() ))[[;
}}
</span>
</p>

| General Information                                                  ||
|:-----------------|---------------------------------------------------:|
| Purchase Amount: | {{Invoice.PurchaseAmount}} {{Invoice.Currency}}    |
| Purchase Price:  | {{Invoice.PurchasePrice}} {{Invoice.Currency}}     |
| Message:         | {{OneRow(Invoice.Message)}}                        |
| Period:          | {{DurationToString(Invoice.Period)}}               |
| Period Interest: | {{Invoice.PeriodInterest}} %                       |
| Installment:     | {{Invoice.Installment}}/{{Invoice.NrInstallments}} |
| Invoice Fee:     | {{Invoice.InvoiceFee}} {{Invoice.Currency}}        |
| Late Fees:       | {{Invoice.LateFees}} {{Invoice.Currency}}          |
| Amount:          | {{Invoice.Amount}} {{Invoice.Currency}}            |
| Amount Paid:     | {{Invoice.AmountPaid}} {{Invoice.Currency}}        |
| Total Amount:    | {{Invoice.TotalAmount}} {{Invoice.Currency}}       |
| **Amount Left**: | **{{Invoice.AmountLeft}} {{Invoice.Currency}}**    |

<button type="button" onclick="ShowDetailedInformation()" class="posButton">Show Details</button>
</div>
<div id="DetailedInformation" style="display:none">

| General Information  ||
|:----------|----------:|
| Is paid | {{Invoice.IsPaid}} |
| Purchase Amount | {{Invoice.PurchaseAmount}} {{Invoice.Currency}} |
| Purchase Price | {{Invoice.PurchasePrice}} {{Invoice.Currency}} |
| Message | {{OneRow(Invoice.Message)}} |
| Period | {{DurationToString(Invoice.Period)}} |
| Period Interest | {{Invoice.PeriodInterest}} % |
| Installment | {{Invoice.Installment}}/{{Invoice.NrInstallments}} |
| Invoice Fee | {{Invoice.InvoiceFee}} {{Invoice.Currency}} |
| Late Fees | {{Invoice.LateFees}} {{Invoice.Currency}} |
| Amount | {{Invoice.Amount}} {{Invoice.Currency}} |
| Amount Paid | {{Invoice.AmountPaid}} {{Invoice.Currency}} |
| Total Amount | {{Invoice.TotalAmount}} {{Invoice.Currency}} |
| **Amount Left** | **{{Invoice.AmountLeft}} {{Invoice.Currency}}** |
| \#Reminders | {{Invoice.NrReminders}} |
| Due Date | {{Invoice.DueDate.ToShortDateString()}} |
| Created | {{Invoice.Created}} |
| Invoice Date | {{Invoice.InvoiceDate.ToShortDateString()}} |

| Personal information about buyer ||
|:----------------|:----------------|
| First name | {{MarkdownEncode(Invoice.FirstName)}} |
| Middle name | {{MarkdownEncode(Invoice.MiddleName)}} |
| Last name | {{MarkdownEncode(Invoice.LastName)}} |
| Personal Number | {{MarkdownEncode(Invoice.PersonalNumber)}} |
| Address | {{MarkdownEncode(Invoice.Address)}} {{MarkdownEncode(Invoice.Address2)}} |
| Area | {{MarkdownEncode(Invoice.Area)}} |
| City | {{MarkdownEncode(Invoice.City)}} |
| Postal Code | {{MarkdownEncode(Invoice.PostalCode)}} |
| Region | {{MarkdownEncode(Invoice.Region)}} |
| Country | {{MarkdownEncode(Invoice.Country)}} |
| Jid | [{{MarkdownEncode(Invoice.Jid)}}](xmpp:{{UrlEncode(Invoice.Jid ?? "").Replace("%40","@")}}) |
| Phone | [{{MarkdownEncode(Invoice.PhoneNumber)}}](tel:{{UrlEncode(Str(Invoice.PhoneNumber ?? "").Replace(" ","")).Replace("%2B","+")}}) |
| e-Mail | [{{MarkdownEncode(Invoice.EMail)}}](mailto:{{UrlEncode(Invoice.EMail ?? "").Replace("%40","@")}}) |

{{if Invoice.IsOrganizational then ]]
| Organizational information about buyer ||
|:----------------------|:----------------|
| Organization | ((MarkdownEncode(Invoice.OrganizationName) )) |
| Department | ((MarkdownEncode(Invoice.Department) )) |
| Role | ((MarkdownEncode(Invoice.Role) )) |
| Organization Number | ((MarkdownEncode(Invoice.OrganizationNumber) )) |
| Address | ((MarkdownEncode(Invoice.OrganizationAddress) )) ((MarkdownEncode(Invoice.OrganizationAddress2) )) |
| Area | ((MarkdownEncode(Invoice.OrganizationArea) )) |
| City | ((MarkdownEncode(Invoice.OrganizationCity) )) |
| Postal Code | ((MarkdownEncode(Invoice.OrganizationPostalCode) )) |
| Region | ((MarkdownEncode(Invoice.OrganizationRegion) )) |
| Country | ((MarkdownEncode(Invoice.OrganizationCountry) )) |
[[}}

{{
if !empty(Invoice.NeuroCreditsContractId) then
(
	PayUrl:="iotsc:"+Invoice.NeuroCreditsContractId;
	PayUrl:=Waher.IoTGateway.Gateway.GetUrl("/QR/"+UrlEncode(PayUrl));
	]]![Purchase contract]([[;
	]]((PayUrl))[[;
	]])[[
)
}}

<div>
<button type="button" onclick="ShowSimpleInformation()" class="negButton">Hide Details</button>
</div>
</div>

![Checkout](/Checkout.md?Description={{UrlEncode("Payment of invoice "+Str(Nr))}}&IsPaid={{Invoice.IsPaid}}&Amount={{Invoice.AmountLeft}}&Currency={{UrlEncode(Invoice.Currency)}}&Country={{UrlEncode(Invoice.Country)}}&Account={{UrlEncode(Invoice.Account)}}&Callback=TAG.Payments.NeuroCredits.NeuroCreditsService.PaymentReceived&State={{UrlEncode(Nr)}}&ExcludeProvider=TAG.Payments.NeuroCredits.NeuroCreditsServiceProvider)