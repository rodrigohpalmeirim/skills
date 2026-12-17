---
name: shopping
description: Find the best real, delivered price for a product, or compare products before buying. Use whenever the user wants to buy something, asks where something is cheapest, wants deals or coupons, or wants help choosing between products.
---

# Shopping

Tell the user what to buy when the choice is open, what they would actually pay, delivered, and where to buy. Deliver to Lisbon, Portugal and price in EUR unless told otherwise.

## Real prices, from a real browser

Listing prices, search snippets and remembered prices have all been badly wrong in past searches. Invoking this skill is the user's request for browser work. From the start, set delivery to Portugal, add the item to the cart, and read the total as deep into checkout as you need without committing the user. If the total sits behind something you can't reach, report what you have as unverified.

Mistakes from past searches:

- The item did not ship to Portugal, or the price belonged to a badly rated marketplace seller. On Amazon, set delivery to Portugal before reading anything.
- The price excluded VAT, or the shipping figure came from a comparator, which shows the minimum.
- The listing was not the product: a different variant, a clone, a title overstating features, or something that did not fit what the user owns.
- A CAPTCHA blocked a store and it was silently dropped. Find the price another way, or list the store as not checked, with a link.

## Buying from outside the EU

Older knowledge is wrong here: the duty-free allowance ended in 2026. For goods shipped to mainland Portugal from outside the EU:

- **Up to €150:** 23% VAT, a €3 customs duty and a €2 handling fee. The duty and fee are charged per article type and carry VAT, so add €6.15 per type. A type is a customs tariff line: five identical T-shirts pay once, a T-shirt and a watch pay twice.
- **Above €150:** VAT, the product's normal duty, the €2 fee, and usually a carrier clearance fee (CTT: €14).
- **AliExpress, Temu and Shein** list prices with VAT but add the duty and fee only in the cart. If you cannot reach the cart, add €6.15 per type and call the total an estimate.
- **A seller that collects nothing at checkout** leaves it all to be paid on arrival, plus CTT's €7 + VAT clearance fee.
- **Stock shipped from an EU warehouse** pays none of this.

Delivery is slow, returns are harder and the handling fee is not refunded, so an EU seller a few euros dearer often wins. The €3 duty lapses on 1 July 2028. If in doubt, recheck [CTT's page](https://www.ctt.pt/particulares/receber/desalfandegar/fim-da-isencao-de-direitos-aduaneiros-em-compras-ate-150-euros-fora-da-uniao-europeia).

## Search widely

The first few results are rarely the best product or the best deal. When the user has not fixed an exact model, search widely twice: first for what to buy, then for where to buy it.

### What to buy

If the choice depends on things the user has not said, such as budget, use, or what they already own, ask a few short questions first.

The models the user named, the ones you remember and the ones every roundup repeats are a starting list, not the field. Your memory of a product category is sometimes out of date, and the best fit is often a model that is not heavily marketed. Starting points: independent test labs and consumer organisations, specialist reviewers for the category, enthusiast forums and subreddits, manufacturers' current line-ups, and retailer category pages filtered to the user's requirements. Look also for the previous generation, the sibling model one step up or down, and brands sold in Europe that English-language reviews skip. Keep going until several new sources in a row name nothing that would make the shortlist.

- **Evidence:** most "best X" articles are affiliate lists that tested nothing. Take names from them, not verdicts. Prefer measurements, and owner reports of how the product held up after months of use.
- **Availability:** a model praised by US reviewers may not be sold in Europe, or is sold under another model number with different specifications.
- **Price before cutting:** get a rough price for every candidate before narrowing the list, since a second-best product can win once prices are known. Verify carts only for the finalists.
- **Settle the specs that decide it:** when a requirement hangs on a spec that sources leave out or disagree on (a feature, a slot, a port, what differs between variants), settle it from the manufacturer before reporting. Read the official spec page, then download the user manual and read the relevant section, including footnotes on which variants a feature applies to. If a page blocks you, try the PDF directly, another regional site of the manufacturer, or a manual mirror. In one past search, a candidate was reported as "couldn't confirm it has debug LEDs" because a third-party summary showed only one of two variant footnotes. The official manual settled it in one step, which the user then had to ask for. Report a spec as unconfirmed only after these sources fail, and say which ones you tried.

Show each finalist with an image, the specifications that matter for this decision side by side, and its best delivered price. Download the images and embed the local files, since stores often block hotlinking.

### Where to buy it

Starting points: KuantoKusta and idealo, search engines, Portuguese retailers, Amazon.es and the other EU Amazons, the manufacturer's store, EU specialist shops, and second-hand sites like OLX or Back Market when used or refurbished would save a lot. Keep going until several new sources in a row fail to beat your best price.

### Work every lever before reporting

A store's listed price is where its total starts, not where it ends. Shipping, codes and thresholds can reorder the ranking: in one past search, the manufacturer's store ranked last on listed price (€62.89) and first once a free-shipping filler and a working code were applied (€52.89). The user had to ask for each of those steps. Do them unprompted. Take initiative.

Do this for every store whose delivered total is within about €10 or 20% of the best, and for any store with clearly better terms (warranty, returns, delivery date). It is not optional:

- **Coupons:** look for codes on the store's own site (banners, newsletter and first-order offers, a sale page) and on two or three aggregator sites, then test every plausible one in the cart. Most aggregator codes are fake, but testing one takes seconds and the odd one works. Report only codes that lowered the total, and list the ones you tried that failed.
- **Free-shipping threshold:** find it on the shipping page. If the basket is short of it, look for the cheapest add-on that closes the gap, ideally something useful with this product (an accessory, a spare part, a consumable). Report it when the add-on costs about the same as the shipping, or less. Check that it fits what the user is buying. If you cannot confirm the fit, say so.
- **Interactions:** recompute after combining levers. A discount can drop the basket below the free-shipping threshold, and some codes exclude reduced items or set a minimum basket. Read the combined total in the checkout and compare it with the alternatives (for example, item plus code plus shipping, against item plus add-on plus code).
- **Deadlines:** if the purchase is within about four weeks of an obvious gift date (Christmas, a birthday the user mentioned), or the user mentions a date, give each finalist's expected arrival date and flag any that might miss it.
- **Quantity:** when the user may buy several, compare the delivered price per unit across multi-packs, multi-buy discounts and combined orders.
- **Timing:** price history (KuantoKusta, Keepa), to tell whether the current price is poor or a sale is close.

Rank the stores by these final totals, not by listed price.

## Report

Before writing it, list the follow-up questions the user would probably ask next: "any discount codes?", "can I get free shipping?", "will it arrive by Friday?", "is it cheaper elsewhere with shipping?". If the research can answer one, go and answer it now. A follow-up the user had to ask is research you skipped. Ask the user only about what research cannot settle, such as their preferences or a fit only the manufacturer can confirm.

Lead with the recommendation, then a table sorted by delivered total, with direct links. Say which totals you read in a cart and which you estimated, the date you checked, and which stores you could not check. When you compared products, list the candidates you ruled out, with one line each on why. Mention anything that could change the decision, such as an unknown seller's reputation, the return policy or the warranty.
