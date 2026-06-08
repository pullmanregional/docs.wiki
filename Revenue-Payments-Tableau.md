# Data Flow in Epic

Visit -> One or many Encounters (Often one) -> Department Charges Posted to Hospital Account, HAR, (Gross Revenue) ->
1. Pre-bill Liability Bucket - Aggregates charges
1. First Coverage - Billed by CPT Code (No longer associated with department(s))
1. First Coverage can be: Contractually Adjusted, Denied, Paid.
1. If a second coverage exists Denials flow through to the second coverage.
1. Second Coverage can be: Contractually Adjusted, Denied, Paid.
1. Self-Pay is the last bucket. Any remainder gets billed to the Patient/Liable party for the visit. 

## Why can we not look at only the encounter Department? - We can it simply isn't as accurate. Something like a C-Section might have ED, MedSurg, and Labor and Delivery Charges associated with the encounter that is attributed to Labor and Delivery. 

## Why can we not back track a payment to the origin charge - Things get billed out by CPT code in Hospital Billing. When using Hospital Billing, a charge, loses it's department association after it goes into the pre-bill liability bucket (HLB). We'd need to swap to professional billing to get true line level department detail. 

# What We Are Gathering

## We are looking at month over month details in Tableau. This is in YYYY-MM Format

# Internal Flow

# How we are calculating

# Things that still need to be polished

