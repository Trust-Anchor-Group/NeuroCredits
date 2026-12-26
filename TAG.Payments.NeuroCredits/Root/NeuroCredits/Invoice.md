Title: Invoice {{Str(Nr).Replace("\r"," ").Replace("\n"," ")}}
Description: Information about invoice {{Str(Nr).Replace("\r"," ").Replace("\n"," ")}}.
Date: 2023-11-06
Author: Peter Waher
Master: /Master.md
Javascript: Settings.js
Javascript: /Events.js
Cache-Control: max-age=0, no-cache, no-store
UserVariable: User
Privilege: Admin.Payments.NeuroCredits
Parameter: Nr
Login: /Login.md

========================================================================

Invoice {{MarkdownEncode(Nr)}}
=================

| General Information  ||
|:----------|----------:|
| Account | <code>{{Invoice:=select top 1 * from TAG.Payments.NeuroCredits.Data.Invoice where InvoiceNumber=Nr;
if !exists(Invoice) then NotFound("Invoice "+Nr+" not found.");
OneRow(s):=empty(s)?"":MarkdownEncode(s.Replace("\r\n","\n").Replace("\r","\n")).Replace("\n","<br/>");
MarkdownEncode(Invoice.Account)}}</code> |
| Is paid | {{Invoice.IsPaid}} |
| Purchase Amount | {{Invoice.PurchaseAmount}} {{Invoice.Currency}} |
| Purchase Price | {{Invoice.PurchasePrice}} {{Invoice.Currency}} |
| Amount | {{Invoice.Amount}} {{Invoice.Currency}} |
| Late Fees | {{Invoice.LateFees}} {{Invoice.Currency}} |
| Invoice Fee | {{Invoice.InvoiceFee}} {{Invoice.Currency}} |
| Amount Paid | {{Invoice.AmountPaid}} {{Invoice.Currency}} |
| Total Amount | {{Invoice.TotalAmount}} {{Invoice.Currency}} |
| **Amount Left** | **{{Invoice.AmountLeft}} {{Invoice.Currency}}** |
| \#Reminders | {{Invoice.NrReminders}} |
| Due Date | {{Invoice.DueDate.ToShortDateString()}} |
| Period | {{Invoice.Period}} |
| Period Interest | {{Invoice.PeriodInterest}} % |
| Installment | {{Invoice.Installment}}/{{Invoice.NrInstallments}} |
| Created | {{Invoice.Created}} |
| Paid | {{Invoice.IsPaid ? Invoice.Paid : ""}} |
| Invoice Date | {{Invoice.InvoiceDate.ToShortDateString()}} |
| External Reference | {{OneRow(Invoice.ExternalReference)}} |
| Message | {{OneRow(Invoice.Message)}} |
{{
if !empty(Invoice.NeuroCreditsContractId) then ]]| Purchase contract | <a href="/Contract.md?ID=((UrlEncode(Invoice.NeuroCreditsContractId) ))" target="_blank">((MarkdownEncode(Invoice.NeuroCreditsContractId) ))</a> |
[[;
if !empty(Invoice.CancellationContractId) then ]]| Cancellation contract | <a href="/Contract.md?ID=((UrlEncode(Invoice.CancellationContractId) ))" target="_blank">((MarkdownEncode(Invoice.CancellationContractId) ))</a> |
[[;
}}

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
| Agent | {{MarkdownEncode(Invoice.Agent)}} |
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

{{if !Invoice.IsPaid then ]]
<button type="button" class="posButton" onclick="ResendInvoice( ((Invoice.InvoiceNumber)) )">Resend Invoice</button>
<button type="button" class="posButton" onclick="OpenUrl('PayInvoice.md?Nr=((Invoice.InvoiceNumber))&Key=((UrlEncode(Invoice.Key) ))')">Payment Link...</button>
[[}}
<button type="button" class="negButton" onclick="Close()">Close</button>
