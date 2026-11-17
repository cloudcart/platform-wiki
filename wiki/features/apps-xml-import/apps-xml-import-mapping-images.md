---
type: feature
nav_path: "Apps → XML Import → Mapping fields"
route_name: apps.xml_import
route_path: /admin/apps/xml_import (Step 2 + Step 3 mapping configuration)
aliases: ["XML Import — image download", "XML Import — base64 image rejection", "XML Import image update deletes existing", "XML Import broken image leaves product without image", "XML Import don't update images", "XML Import some rows missing", "XML импорт снимки", "XML импорт изтрива снимките"]
tags: [apps, imports, xml, mapping, images]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[apps-xml-import]]; an aspect of [[apps-xml-import-mapping-fields]].

# XML Import — image mapping

## Purpose

How XML Import handles the images it maps: they are downloaded into CloudCart's media library, an image update deletes the existing images first (so a broken feed URL can leave a product with no image), and inline base64 images are not supported (the rows are dropped silently).

## Where to find it

Apps → XML Import → Step 2 (tag mapping): the **Images** field and its per-field Update checkbox.

## What the merchant can do here

- Map the image URL tags (main + gallery).
- Leave **Images** unchecked for update on later runs, to keep the images already in place.

## Settings & fields

The **Images** group (image URL, main + gallery) is in the mappable-groups table on [[apps-xml-import-mapping-fields]].

## Business rules

### Images — downloaded into CloudCart media library

Image URLs from the XML are downloaded — **CloudCart stores each image in its own media library**. Not hot-linked. On updates, images are replaced if the URL differs (effectively comparing source URL, not content checksum). Variant images are queued separately as a background job.

### Image update is delete-first — a broken feed URL can leave the product with no image

When **Images** is marked updatable in Step 2, every re-import compares the feed's image **URLs** against the stored ones (a URL hash, not the content). If they differ, the importer **deletes the product's existing images first** (and clears `image_id`), then downloads the new URLs. Because the "changed" test is purely the URL, a feed that points an image at a **new but broken / unreachable URL** still counts as changed: the old image is deleted, the new download then fails, and **the product is left with no image at all**. The deletion is **not rolled back** when the download fails.

What avoids it:

- **Leaving Images unchecked for update** on subsequent runs — the replace path then never runs and existing images are preserved (the importer only re-evaluates images when the field is marked updatable). This is the safe choice once the catalogue's images are in place and only price / stock need refreshing.
- A feed that **omits the image field entirely** is safe — an empty new-image set short-circuits before any deletion. The risk is specifically a *present but broken* image URL, not a missing one.

### Base64 inline images — NOT supported (rows dropped)

Rows where the XML contains inline base64-encoded image data (`base64,...` substring) are **dropped silently** before being queued for insert. The merchant must supply image URLs, not embedded data. This is a defensive cap on memory / row size — a 5 MB inline-base64 image would explode the queue payload.

The silent-drop matters: the merchant won't see an error, just fewer products imported than expected. Support tickets reporting "some rows missing" should check whether the source feed embeds images inline.

## Related

- [[apps-xml-import]] — hub.
- [[apps-xml-import-mapping-fields]] — every mappable field and the per-field Update checkbox.
- [[apps-xml-import-job-pipeline]] — how mapped rows are queued and inserted.
- [[apps-xml-import-step2]] — the tag-mapping screen.
- [[products-products]] — the product editor where the images show up.

## Open questions

_None._
