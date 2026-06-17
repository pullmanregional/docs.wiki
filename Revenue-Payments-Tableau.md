# Data Flow in Epic

Visit -> One or many Encounters (Often one) -> Department Charges Posted to Hospital Account, HAR, (Gross Revenue) ->
1. Pre-bill Liability Bucket - Aggregates charges
1. First Coverage - Billed by CPT Code (No longer associated with department(s)) If they have a department associated it is "CC WPL BUSINESS OFFICE". 
1. First Coverage can be: Contractually Adjusted, Denied, Paid.
1. If a second coverage exists Denials flow through to the second coverage.
1. Second Coverage can be: Contractually Adjusted, Denied, Paid.
1. Self-Pay is the last bucket. Any remainder gets billed to the Patient/Liable party for the visit. 

<img width="618" height="650" alt="PaymentsRevenueDataflow" src="https://github.com/user-attachments/assets/6a4f8f32-1c75-47d7-90f7-fd5a13f3bb0f" />

# Internal Data Flow
We currently are not ingesting any data into databases. In our warehouse we run SQL queries and export to CSV. We copy those csv files to the file share. The logic is housed in the Report directory in a python file called revenue_payments_tableau_data.py. This file also builds the backbone scaffolding nightly to compensate for date range changes. 

Due to the condensed nature of the data being month by month, there is no PHI in the data set. 

This dashboard can be found in our file share in Dashboard\Tableau, it may be moved in the future. Consult the code for the location if you cannot find it there. 

<img width="478" height="359" alt="image" src="https://github.com/user-attachments/assets/a5264ec0-ffad-45ad-b98f-7b5b9b11b4cd" />


## Epic's helper guides:
[COG230 Revenue Data Model](https://galaxy.epic.com/?#Browse/page=8400!68!240!3785569,3785578,100205398,100205409&from=Galaxy-Redirect)

[COG421i Resolute Claims Data Model](https://galaxy.epic.com/?#Browse/page=8400!68!240!3944619,3381877,3387723,3523340,3398362&from=Galaxy-Redirect)

[COG425i Resolute Hospital Billing Supplemental Data Model](https://galaxy.epic.com/?#Browse/page=8400!68!240!3916189,3926277,3086129,3086143)

# What We Are Gathering

* We are looking at month over month details in Tableau. This is in YYYY-MM Format
 * We have to build a scaffolding that contains two columns with every unique YYYY-MM and Department Combination. This is the backbone of the filters. 
* Charges - Line by line transactions are pulled into the warehouse. We then aggregate them by Post Date, Department, and Sum the total. 
* Aged Accounts Receivables - We have this data pulled in regularly every day into the warehouse. We are taking the Average Total Accounts and Amount. By aged days grouped by Month. This gets us the average running total for the month. 
  * We could get down to a daily level detail here, but it would mismatch the other data.
* Denials - These are defined in the database and associated with a department. Denials come in two types, claim denial, and line level denial. Claim denial we are looking back to the claim line items that were denied finding the associated departments. Line level has a department associated but it is unclear where this department field is coming from. It appears it is an automated matching process that occurs with the original charge line. So there is some method of back tracking from denials to charges, which would imply that payments likely backtrack too but it is unclear how and where.  

# Internal Flow

* Charges
  * Line level detail per transaction -> ingest all -> transform into monthly aggregates for dashboard
* AR
  * Has running totals day by day -> transformed into monthly averages to align with dashboard. 
  * Also important to note we do not have AR at department level. 
* Denials
  * We are getting line level detail -> ingest all -> transform into monthly total denial dollars by type, department, and month.
    * At time of writing this is roughly 75% of denial dollars. 
  * For those without line level detail we are attributing the percentage of charges posted to a HAR by a department * denial amount. 
    * At time of writing this is roughly 25% of denial dollars. 
* Payments
  * Payments do not have a direct link back to charge department. What we are doing instead is looking a the percentage of charges posted to a HAR by a department and multiplying the payment by that to get a dollar figure by department. It was noted that this is imperfect as some charges are low such as a bed may be charged at a low rate but medicare has a higher flat rate they pay. Or labs might charge some amount and be completely denied however are being attributed some percentage of the payment. Ideally we will find a way to link this back clearly but currently by using Hosptial Billing after Charges hit the Hospital Account the department becomes the business office. 

All of those produce csv files of data for tableau to use currently.

# Things that still need to be polished

## Why can we not look at only the encounter Department? 
We can, it simply isn't as accurate. Something like a C-Section might have ED, MedSurg, and Labor and Delivery Charges associated with the encounter that is attributed to Labor and Delivery. 

## Why can we not back track a payment to the origin charge?
Things get billed out by CPT code in Hospital Billing. When using Hospital Billing, a charge loses it's department association after it goes into the pre-bill liability bucket (HLB). We'd need to swap to professional billing to get true line level department detail. 

## Why Month by Month?
Tableau did not handle the transaction level of detail well. There are optimizations that can be made. However, we noticed in some cases 30 second or more delays in Tableau dealing with line level data. That is why we are summarizing by month. If we need to drill into something more specific, we should identify what that is before we simply dump everything at a line level and spend a bunch of time trying to optimize it. 
