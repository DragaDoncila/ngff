---
authors:
  - name: Draga Doncila Pop
    github: DragaDoncila
    affiliation: Image Cooperative
    role: Corresponding Author
    date: "2026-12-23"
  - name: Juan Nunez-Iglesias
    github: jni
    affiliation: Image Cooperative
    date: "2026-12-23"
reference_pr: https://github.com/ome/ngff/pull/XXX
manual_status: D1
status_note: PR open
description: "Proposing updating the `multiscales` node by renaming it to `image`, separating the reference resolution from derived levels, and allowing it to be declared on Zarr arrays directly"
date: "2026-12-13"
---

# RFC-19: Updating the `multiscales` node for clarity, flexibility and single-resolution support.

(rfcs:rfc19)=

```{toctree}
:hidden:
:maxdepth: 1
comments/indexAdditional
versions/index
```

Summary: Proposing updating the `multiscales` node by renaming it to `image`, separating the reference resolution from derived levels, and allowing it to be declared on Zarr arrays directly.

## Status

```{rfc-status}
```

## Overview

This proposal updates the data model of the `multiscale` node proposed in RFC-8
to align more closely with the conceptual model and improve support for
single-resolution images.

Specifically we propose renaming `multiscales` to `image` and:

- defining the reference resolution and its derived levels in separate
attributes; this formalises the special role the reference resolution already
plays in interpreting the remaining levels, and
- explicitly allowing `image` metadata to be stored directly on a Zarr array,
thereby eliminating the need for a Zarr group for simple images

Together these changes serve to clarify the data model for images and promote
the compact storage of single-resolution images as a first-class use-case in
OME-Zarr.

## Background

### Images in OME-Zarr today

Up to and including
[version 0.6](https://ngff.openmicroscopy.org/specifications/0.6/index.html),
OME-Zarr describes an image with `multiscales` metadata on a Zarr group.
The specification says that an image "is stored in a multiple resolution
representation": a list of arrays (in the Zarr group holding the `multiscales`
metadata) ordered from the highest to the lowest resolution.
[RFC-8](../8/index.md) carries this model into its `multiscale` node, whose
`data` field holds the same ordered list.
An image with a single resolution is therefore written as a multiscale with one
entry, in a group that wraps one array.

The first entry in the list is not like the others:

- it is the only level that doesn't have downsampling transformations,
- all other transformations on levels are defined relative to it, and
- it serves as the input to the coordinate transformation from image to physical
space.

None of this is visible in the structure of the metadata, but is prescribed in
the normative text of the specification.

### Multiscale images in other formats

That the first entry in the list is the highest resolution is not the only
convention in use.
JPEG 2000, for example, numbers resolution levels from the lowest resolution,
and coarsest-first storage is also common in web-map or zoom-level-focused
software.

Several formats instead separate the full-resolution image from the
reduced-resolution copies derived from it, as we suggest doing in this proposal.
OME-TIFF stores the
[sub-resolutions of a pyramid in SubIFDs](https://ome.github.io/design/OME005),
the child image directories of the full-resolution image.
TIFF marks overviews (sub-resolutions) with the reduced-resolution flag of its
`NewSubfileType` tag, and GDAL, which reads GeoTIFF and Cloud Optimized GeoTIFF,
exposes the full-resolution band and
[its overviews](https://gdal.org/en/stable/api/gdalrasterband_cpp.html)
separately.
Similarly, GDAL can add overviews to an image it does not modify, by
[writing them to a sidecar file](https://gdal.org/en/stable/programs/gdaladdo.html).

### Earlier discussion

[The first draft of RFC-8](https://ngff.openmicroscopy.org/rfc/8/versions/v1-2026-08/index.html#rfcs-rfc8-v1-singlescale-node)
introduced a `singlescale` node and composed each `multiscale` of multiple
`singlescale` nodes.

Commenters questioned whether the `singlescale` node **could** exist outside a
multiscale, and how duplicated metadata would be kept consistent
([comment 1](../8/comments/1/index.md), [comment 2](../8/comments/2/index.md)).
Some also argued that metadata should be allowed on Zarr arrays to support
single images.
The node was removed, and "Singlescale images" was listed among the features
deferred to a later sub-RFC - this RFC.

Participants at the 2026 OME-Zarr hackathon in Zürich agreed that the question
should be decided before OME-Zarr 1.0, and discussed a separate node type stored
on arrays, which could not be turned into a multiscale by changing metadata
alone.
Responses on
[image.sc](https://forum.image.sc/t/2026-ome-zarr-hackathon-zurich-should-ome-zarr-support-images-maybe/123104)
balked at that limitation, and also raised concerns about having two node types
that both describe images.
This RFC instead proposes a single node type for images with and without lower
resolutions.
An outline of it has been discussed in
[ome/ngff#706](https://github.com/ome/ngff/issues/706).

### Motivating use cases

- **Datasets of many single-resolution images** arise in screening, phenotyping
and cytometry.
[OME-Zarr conversions of LINCS Cell Painting plates](https://github.com/broadinstitute/lincs-cell-painting)
store both single-level and two-level OME-Zarrs per field
([example field](https://ome.github.io/ome-ngff-validator/?source=https://cellpainting-gallery.s3.amazonaws.com/cpg0004-lincs/broad/images/2016_04_01_a549_48hr_batch1/images_zarr_050/SQ00014812__2016-05-23T20_44_31-Measurement1.ome.zarr/A/1/0)),
and
[JUMP-lite](https://github.com/afermg/JUMP_lite/blob/main/cpg_upload/JUMP_LITE_README.md)
stores 655,101 imaged sites as bare Zarr arrays.
If one wanted to write these as OME-Zarrs today, they'd need to add a group and
its `zarr.json` around every array.
- **Images that are large only in non-displayed dimensions** have very many
frames that individually are small, or a long spectral axis.
Examples include
[calcium imaging](https://pmc.ncbi.nlm.nih.gov/articles/PMC6342523/) (116,043
frames of 512 × 512),
[voltage imaging](https://pmc.ncbi.nlm.nih.gov/articles/PMC8075204/) (10,000 to
20,000 frames, at most 512 × 128), and
[single-molecule localization microscopy](https://srm.epfl.ch/srm/dataset/challenge-2D-real/index.html)
(9,990 frames of 128 × 128).
- **Tooling convenience**: many image processing algorithms and intermediate
pipeline steps work on a single Zarr array.
Today, working with OME-Zarr in these tools requires some extra bookkeeping:
OME-Zarr readers can read the levels, but an intermediate array must be written
out with a different API OR be wrapped in a group if it is to be valid OME-Zarr.

The goal of this proposal is to improve the OME-Zarr `multiscales` data model to
make working with these use cases in OME-Zarr elegant, convenient and efficient,
*without* compromising the use-cases at which OME-Zarr already excels.

## Proposal

This RFC makes three changes to the `multiscale` node of [RFC-8](../8/index.md):

1. **Rename** `multiscale` to `image`.
2. **Separate** the reference-resolution array from the other resolutions of the
image.
3. **Allow** an `image` to be stored on a Zarr array, so that a simple image
does not need a Zarr group.

### Renaming `multiscale` to `image`

We propose that, for clarity, the `multiscale` node should be renamed to
`image`.

While the word `image` does not describe every kind of array that OME-Zarr could
hold, e.g. graph data, audio recordings or electrophysiology traces, the `image`
node is not intended to support all of them.
RFC-8's building blocks (locators, traits, etc.) and its extension mechanism
enables the development of dedicated node types for such data, rather than
overloading `multiscales`.

In the OME-Zarr specification generally, and in RFC-8, the `multiscale` metadata
is described as representing "an image stored in a multiple resolution
representation".
We propose baking this description into the name of the node itself.


Everything else about the node carries over from the `multiscale` node of RFC-8:
its `id`, `name`, `coordinate_systems`, `coordinate_transformations` and
`traits`, the rules for node definitions and node references, and its place as a
leaf node.

An `image` node reference has the same fields as a `multiscale` node reference,
with `"type": "image"`.

The `image` node type is a core type: implementations MUST support it.

### Separating `data` and `levels`

In RFC-8, the first entry in a `multiscale`'s list of arrays is special (see
[Images in OME-Zarr today](#images-in-ome-zarr-today)).
This RFC makes that role explicit.

The `data` field of an `image` node locates ONLY the **reference-resolution
array**: the array that the coordinate transformations of the image and the
transformations of the levels are defined against.
For today's `multiscales`, this is the highest-resolution array i.e. the first
entry in the `data` list.

The `levels` field is a list of the other resolutions of the image, each a
downsampled copy of the reference-resolution array stored in a Zarr array of its
own and described by transformations relative to the reference resolution i.e.
any remaining entries in today's `data` list.
An image with no other resolutions has an empty `levels` list.

We detail the schemas and rules surrounding these fields below.

(rfcs:rfc19:image-node-schema)=
#### `image` Node type

An `image` node represents an OME-Zarr image.

Its reference-resolution array is located by its `data` field, and its other
resolutions, if any, are described by its `levels` field.

An `image` node definition is either the content node of its own metadata
document or nested in the `nodes` field of a `collection` node definition.
A collection includes an image defined elsewhere with an
[`image` node reference](#image-node-reference).
Note, this is the same as for the `multiscale` node of RFC-8.

##### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"image"`. |
| `"id"` | string | yes | Value MUST be the identifier of the declared object. IDs MUST be unique within the JSON document where they are defined. IDs MUST follow the [ID rules](../8/index.md#ids). |
| `"name"` | string | no | Value MUST be a non-empty string intended for human-readable display. |
| `"data"` | object | yes | Value MUST be a [locator](../8/index.md#locator-interface) that locates the reference-resolution Zarr array of the image. See [Field: `data`](#rfcs:rfc19:image-field-data). |
| `"levels"` | array | yes | Value MUST be an array of [level](#rfcs:rfc19:level) objects, ordered from the highest to the lowest resolution. See [Field: `levels`](#rfcs:rfc19:image-field-levels). |
| `"coordinate_systems"` | array | yes | Value MUST be an array of [`coordinate_system`](../8/index.md#coordinate_system-declaration-type) objects. |
| `"coordinate_transformations"` | array | yes | Value MUST be an array of [`Coordinate Transformation`](../8/index.md#coordinate-transformation-interface) objects that relate the image to its coordinate systems. See [Field: `coordinate_transformations`](#rfcs:rfc19:image-field-coordinate-transformations). |
| `"traits"` | array | no | Value MUST be an array of `Trait` objects. [See traits section](../8/index.md#trait-interface). |

This table defines an `image` node definition, which MUST NOT have a `ref`
field.

(rfcs:rfc19:image-field-data)=
##### Field: `data`

The `data` field of an `image` node is a locator identifying the
**reference-resolution array** of the image: the array that the
`coordinate_transformations` of the image and the downsampling transformations
of its levels are defined against.

- The locator MUST locate a Zarr array.
- The locator MUST NOT contain an `id` step, as an `id` step selects a
declaration and not an array.

(rfcs:rfc19:image-field-levels)=
##### Field: `levels`

The `levels` field is REQUIRED.
It lists the resolutions of the image other than the reference resolution, which
is located by `data` and is not part of the list; see
[Levels](#rfcs:rfc19:levels).
An image without other resolutions has an empty list, `"levels": []`.

(rfcs:rfc19:image-field-coordinate-transformations)=
##### Field: `coordinate_transformations`

The requirements that RFC-8 states for the `coordinate_transformations` of a
`multiscale` node, in its
[`Coordinate Transformation` interface](../8/index.md#coordinate-transformation-interface),
apply to the `coordinate_transformations` of an `image` node, with the `image`
node in place of the `multiscale` node:

- Exactly one transformation MUST have an `input` that locates the enclosing
`image` node.
This `input` stands for the reference-resolution array located by the `data`
field.
- The `output` of that transformation MUST locate a coordinate system in the
`coordinate_systems` field of the image.
This coordinate system is the _intrinsic_ coordinate system of the image.
- Further transformations MAY relate the intrinsic coordinate system to other
coordinate systems in the `coordinate_systems` field of the image.

##### Examples

An `image` node definition stored in a Zarr group, with one lower level:

```
image.ome.zarr/
  zarr.json       group; attributes.ome has the image node
  s0/             reference-resolution array
  s1/             lower level
```

The examples show only the `ome` attribute, without extension manifest or
traits.

```jsonc
{
  "ome": {
    "version": "0.x",
    "content": {
      "type": "image",
      "id": "000001",
      "name": "cells",
      "data": {"steps": [{"type": "zarr", "path": "s0"}]},
      "levels": [
        {
          "name": "s1",
          "data": {"steps": [{"type": "zarr", "path": "s1"}]},
          "downsampling_transformations": [
            {"type": "scale", "scale": [1, 2, 2]},
            {"type": "translation", "translation": [0, 0.5, 0.5]}
          ]
        }
      ],
      "coordinate_systems": [{"type": "coordinate_system", "id": "000002", "name": "physical", "axes": [...]}],
      "coordinate_transformations": [
        {
          "type": "scale",
          "scale": [1, 1, 1],
          "input": {"steps": [{"type": "id", "id": "000001"}]},
          "output": {"steps": [{"type": "id", "id": "000002"}]}
        }
      ]
    }
  }
}
```

Here, we show the skeleton of the two different formats:

```jsonc
// RFC-8 multiscale
"data": [
  {"ref": {"steps": [{"type": "zarr", "path": "s0"}]}},
  {"ref": {"steps": [{"type": "zarr", "path": "s1"}]}, "downsampling_transformations": [...]}
]

// image
"data": {"steps": [{"type": "zarr", "path": "s0"}]},
"levels": [
  {"data": {"steps": [{"type": "zarr", "path": "s1"}]}, "downsampling_transformations": [...]}
]
```

This skeleton is of an image with no additional resolutions:

```jsonc
{
  "ome": {
    "version": "0.x",
    "content": {
      "type": "image",
      "id": "000001",
      "name": "cells",
      "data": {"steps": [{"type": "zarr", "path": "s0"}]},
      "levels": [],
      "coordinate_systems": [...],
      "coordinate_transformations": [...]
    }
  }
}
```

(rfcs:rfc19:image-node-reference)=
#### `image` Node reference

An `image` node reference is an entry in the `nodes` field of a
[`collection` node](../8/index.md#collection-node-type) that includes an `image`
node defined elsewhere, e.g. in another metadata document.
It follows the rules in
[Node definitions and node references](../8/index.md#node-definitions-and-node-references).
It is identical to the `multiscale` node reference of RFC-8, save for the `type`
string.

##### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"image"`. |
| `"id"` | string | yes | Value MUST be the identifier of the node reference. IDs MUST be unique within the JSON document where they are defined. IDs MUST follow the [ID rules](../8/index.md#ids). The value MAY differ from the `id` of the referenced node. |
| `"name"` | string | no | Value MUST be a non-empty string intended for human-readable display. In the context of the referencing collection, it replaces the `name` of the referenced node. |
| `"ref"` | object | yes | Value MUST be a [locator](../8/index.md#locator-interface) that locates an `image` node: the content node of another metadata document, which MAY be stored on a Zarr array (see [Images on Zarr arrays](#images-on-zarr-arrays)), or an `image` node declared in the same or another metadata document, e.g. with a final `id` step. |
| `"traits"` | array | no | Value MUST be an array of `Trait` objects. [See traits section](../8/index.md#trait-interface). In the context of the referencing collection, they are merged with the traits of the referenced node. |

An `image` node reference MUST NOT contain any other fields; in particular, it
MUST NOT contain the body fields of the [`image` Node type](#image-node-type).

For example, a collection that includes the image stored in the Zarr group
`./cells`:

```jsonc
"nodes": [
  {
    "type": "image",
    "id": "000002",
    "name": "cells",
    "ref": {"steps": [{"type": "zarr", "path": "./cells"}]}
  }
]
```

(rfcs:rfc19:levels)=
#### Levels

The `levels` field of an `image` node holds an array of level objects.
It describes the resolutions of the image other than the reference resolution,
i.e. other than the array located by the `data` field.
These are downsampled copies of the reference-resolution array, each stored in a
Zarr array of its own.

The resolutions of an image are not themselves nodes.
The reference-resolution array is located by the `data` field of the `image`
node and, since it has no ID, it is not a declaration either.
The other resolutions are described by the `levels` array, whose level objects
are neither nodes nor declarations: they have no `id`, they cannot appear in a
`nodes` array and they cannot be the `content` of an OME-Zarr envelope.

The `levels` array follows these rules:

- It MUST be ordered from the highest to the lowest resolution.
It MAY be empty: `"levels": []` describes an image without other resolutions,
i.e. a single-resolution image.
- The Zarr arrays located by the level objects MUST have the same data type and
the same number of dimensions as the reference-resolution array, unchanged from
prior versions of the specification.
- The Zarr arrays located by the level objects are not entities of their own.
They SHOULD NOT carry OME metadata, and if they do, it MUST be ignored when they
are read through the image.
The reference-resolution array is not subject to this rule: an image stored on a
Zarr array has its metadata on its reference-resolution array (see
[OME-Zarr array](#ome-zarr-array)).

(rfcs:rfc19:level)=
##### Level

A level object represents one resolution of an image other than the reference
resolution.
Level objects replace the multiscale array objects of RFC-8 for such
resolutions.

###### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"name"` | string | no | Value MUST be a non-empty string intended for human-readable display. |
| `"data"` | object | yes | Value MUST be a [locator](../8/index.md#locator-interface) that locates a Zarr array, e.g. `{"steps": [{"type": "zarr", "path": "s1"}]}`, and MUST NOT contain an `id` step. |
| `"downsampling_transformations"` | array | yes | Value MUST be an array of [`Downsampling Transformation`](../8/index.md#downsampling-transformation-interface) objects, from this resolution to the reference-resolution array in `data`. |

###### Field: `data`

The `data` field of a level object is a locator field with the same meaning as
the `data` field of the `image` node: it locates a Zarr array.
It replaces the `ref` field of the multiscale array objects of RFC-8, so that
both fields of an image that locate an array have the same name.

###### Field: `downsampling_transformations`

Every level object MUST have a `downsampling_transformations` field: the
reference-resolution array is not one of the levels, so none of them is exempt,
unlike the first item of the `data` field of a `multiscale` node.
It

- is an array of objects that conform to the
[`Downsampling Transformation` interface](../8/index.md#downsampling-transformation-interface),
and
- contains and only contains either a single `scale` transformation, or a
`scale` transformation followed by a `translation` transformation.

The `input` and `output` of these transformations are implicit: the `input` is
the array coordinate system of the level, and the `output` is the array
coordinate system of the reference-resolution array located by the `data` field
of the enclosing `image` node.

The `scale` of a level object SHOULD NOT have a component smaller than 1:
`levels` describes downsampled copies.
Resolutions that are finer than the reference resolution, or that have a
different data type, are not covered by `levels` (see the
[open questions](#open-questions)).
Implementations are not required to verify this.

### Images on Zarr arrays

The common understanding of OME-Zarr has been that its metadata, and therefore a
multiscale, lives on a Zarr group.
The specification frequently refers to a "multiscale group", and RFC-8 defines a
metadata document as the `zarr.json` of a Zarr group or a standalone JSON file.

This RFC proposes that an `image` MAY be stored on a Zarr array.

A single-resolution image can then be one array with one `zarr.json`, with no
group around it.

An image stored in a Zarr group, with or without other resolutions, remains
valid, and so does everything that is valid in RFC-8 today.

(rfcs:rfc19:ome-zarr-array)=
#### OME-Zarr array

This form of [metadata storage](../8/index.md#metadata-storage) is added to the
[OME-Zarr group](../8/index.md#ome-zarr-group) and
[Standalone JSON](../8/index.md#standalone-json) forms of RFC-8.

An OME-Zarr envelope MAY be stored in the `ome` key of the `attributes`
container in the `zarr.json` file of a Zarr array.
The `zarr.json` of the array is then a metadata document, and the following
rules apply:

- The content node of the metadata document MUST be an `image` node definition.
This RFC defines no other node type for Zarr arrays.
- The `data` field of that `image` node MUST be `{"steps": [{"type": "zarr"}]}`:
a locator whose only step is a `zarr` step without `path`, which locates the
Zarr array itself.
- The current location at the start of the first step of a locator in the
metadata document is the Zarr array.
(RFC-8 defines it as the Zarr group whose `zarr.json` contains the locator
field, or the directory of the standalone JSON file.)
As the `path` of a `zarr` step requires the current location to be a Zarr group,
a locator in the metadata document reaches other Zarr nodes with a `relative`
step followed by a `zarr` step without `path`.

```
image.ome.zarr/
  zarr.json       the array; attributes.ome is below
  c/...           chunks
```

```jsonc
{
  "ome": {
    "version": "0.x",
    "content": {
      "type": "image",
      "id": "000001",
      "name": "cells",
      "data": {"steps": [{"type": "zarr"}]},
      "levels": [],
      "coordinate_systems": [{"type": "coordinate_system", "id": "000002", "name": "physical", "axes": [...]}],
      "coordinate_transformations": [
        {
          "type": "scale",
          "scale": [1, 1, 1],
          "input": {"steps": [{"type": "id", "id": "000001"}]},
          "output": {"steps": [{"type": "id", "id": "000002"}]}
        }
      ]
    }
  }
}
```

##### Other resolutions of an image on a Zarr array

A Zarr array cannot contain other nodes, so the other resolutions of an image
stored on an array can only be arrays beside it.
Sibling resolutions can be located with a `relative` step followed by a `zarr`
step without `path`:

```
image.ome.zarr/
  zarr.json       plain group, no OME metadata
  img/            the array; attributes.ome has the image
  img_s1/         lower level
```

```jsonc
{
  "data": {"steps": [{"type": "zarr"}]},
  "levels": [
    {
      "name": "s1",
      "data": {"steps": [{"type": "relative", "path": "../img_s1"}, {"type": "zarr"}]},
      "downsampling_transformations": [
        {"type": "scale", "scale": [1, 2, 2]},
        {"type": "translation", "translation": [0, 0.5, 0.5]}
      ]
    }
  ]
}
```

As with `collections` and RFC-8's `multiscale`, resolutions may be hosted
remotely or pointed to with absolute paths, depending on the outcome of the
References sub-RFC.

### Open questions

- **Whether `levels` should be extensible.**
We considered making `levels` a typed object with an extension point, so that
extensions could define derived resolutions that are not downsampled copies of
the reference resolution, e.g. resolutions that are finer than it, that have a
different data type, or that are computed when they are read.
We could not find a compelling use case for it, so `levels` is a list of
downsampled arrays.
If you have one, please let us know.
Adding it later would change `levels` from an array to an object and would be a
breaking change.
- **Recording how the levels were made**, in a dedicated core trait type i.e.
bringing back something akin to the `type` and `metadata` keys introduced in
RFC-5.
- **How the `legacy_multiscale` of RFC-8, a deferred sub-RFC, maps to an
`image`, if at all?**
- **The final names** of the node, the fields and the types.

## Requirements

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in [IETF RFC 2119](https://tools.ietf.org/html/rfc2119)

## Stakeholders

Facilitator:

- TODO

Reviewers:

- TODO

Consulted:

- TODO

Socialization:

- Discussion of the `singlescale` node of RFC-8 v1 and its removal (see
[Earlier discussion](#earlier-discussion))
- [Hackathon](https://forum.image.sc/t/2026-ome-zarr-hackathon-zurich-should-ome-zarr-support-images-maybe/123104)
on whether OME-Zarr should support single images, 2026 OME-Zarr hackathon in
Zürich
- [ome/ngff#706](https://github.com/ome/ngff/issues/706)

## Implementation

<!--
Many RFCs have an "implementation" section which details how the implementation
will work. This section should explain the rough specification changes. The
goal is to give an idea to reviewers about the subsystems that require change
and the surface area of those changes.

This knowledge can result in recommendations for alternate approaches that
perhaps are idiomatic to the project or result in less packages touched. Or, it
may result in the realization that the proposed solution in this RFC is too
complex given the problem.

For the RFC author, typing out the implementation in a high-level often serves
as "[rubber duck debugging](https://en.wikipedia.org/wiki/Rubber_duck_debugging)" and you can catch a lot of
issues or unknown unknowns prior to writing any real code.
-->

This RFC has not been implemented yet.

The surface area, from the smallest change to the largest:

- **Rename.**
The `type` string of the node changes from `multiscale` to `image`, in the
specification, in the JSON schemas, and in every library that reads or writes
the node.
- **Reference resolution and other levels.**
The first entry of the `data` list of a `multiscale` becomes the `data` locator,
and the remaining entries become the entries of `levels`, with their `ref`
renamed to `data`.
A reader that wants all resolutions as one list builds it from `data` followed
by the entries of `levels`, and a writer of a single-resolution image writes an
empty `levels`.
The mapping from RFC-8 metadata is mechanical and does not touch the Zarr
arrays.
- **Metadata on Zarr arrays.**
This is the largest change.
A reader that opens a path must look for the `ome` attribute in the `zarr.json`
of an array as well as of a group, and resolve the locators of such a document
from the array, with other resolutions beside it.
Writers that do not store images on arrays are not affected by it, but a reader
that does not support the array form cannot open an image stored on an array.

The components affected:

- **The specification and its schemas:** the sections that define the
`multiscale` node, its array objects and the metadata storage forms.
- **Libraries that parse and validate OME-Zarr metadata:** all three changes
above.
- **Writers:** the rename and the `data`/`levels` split, plus the array form if
they want to write single-resolution images without a group.
- **Viewers and other tools that read through a library:** the metadata
structure returned by the libraries may change.
- **Validators:** the same schema changes, and the extra rules of the array form
(the `data` of an image stored on an array is `{"steps": [{"type": "zarr"}]}`).

## Drawbacks, risks, alternatives, and unknowns

This RFC is a breaking change to a node proposed in RFC-8, which is almost ready
for review, and part of it is contested.
The concerns below were raised on
[ome/ngff#706](https://github.com/ome/ngff/issues/706) and at the hackathon.

### Breaking change to RFC-8

The `multiscale` node is renamed, the `data` field changes meaning and the node
gains a `levels` field.
Metadata written for RFC-8 as it stands is therefore not valid under this RFC,
and implementations that have started to follow RFC-8 must change.
Messaging to the community about the stability of RFC-8 is important while this
proposal is still being considered.
[Compatibility](#compatibility) describes the mapping, which is mechanical and
does not touch the Zarr arrays.

### Levels beside a single-resolution image

Reviewers pointed out that an image stored on a Zarr array gains other
resolutions only as arrays beside it, because an array cannot contain other
nodes (see
[Other resolutions of an image on a Zarr array](#other-resolutions-of-an-image-on-a-zarr-array)).
In a store that holds many images, the arrays `s1`, `s2` and so on of every
image could then sit next to each other, and only some of them could be opened
as an image by a reader.
A writer that wants to add levels to such an image would also have to choose
names that no other image in the store uses, which it cannot know without
listing the store, and listing requires a permission that an object store may
not grant.
These layouts are a consequence of adding levels after the fact to an image that
was written as a single array.
They are avoided when the image is written in a group, as it is today, so a
writer that expects to add levels can do so.
Beyond that, a `collection` already allows the on-disk (and, pending a decision
on the References RFC, beyond) layout of the images of a store to be chosen
freely.
Careful consideration of these layouts will already be required by OME-Zarr
writers and users of the format.
This proposal does not meaningfully change that.

### Readers handle metadata on arrays and on groups

A reader that is given a path can no longer assume that the `ome` attribute is
on a group.
It must check whether it is on an array or a group, and when it is on an array
it must reach any other resolutions through the location of that array.
This requires the reader to resolve a `relative` step itself rather than relying
on the Zarr API, which does not accept a `..` path.
This is the largest implementation cost of the RFC (see
[Implementation](#implementation)).
Resolving relative locators is already required of readers of RFC-8 metadata, so
most libraries would already need to implement the `relative` locator machinery.
The array form is separable from the rest of the RFC, which is why it is also
listed as an alternative below.

### Alternatives

#### Defer metadata on arrays

The `image` rename and the separation of `data` and `levels` could be accepted
now, and "[Images on Zarr arrays](#images-on-zarr-arrays)" taken as a separate
RFC that runs in parallel, as was done for RFC-14 on remote references.
This would make room for metadata on arrays later as a non-breaking change,
allowing for more time for discussion on the array-storage component of this
RFC, and decouple it from the 1.0 release.

### Unknowns

The [Open questions](#open-questions) of the Proposal are unresolved: whether
`levels` should be extensible, whether to record how levels were made, how/if
`legacy_multiscale` maps to an `image` and the final names.

## Compatibility

Existing RFC-8-compliant `multiscale` nodes can be turned into `image` nodes
with metadata-only changes.

The conversion does not touch the Zarr arrays.
In the `zarr.json`:

- The `type` of the node changes from `multiscale` to `image`.
- The first entry of the `data` list becomes the `data` locator: its `ref` is
the new `data`, and its `name`, if it has one, is dropped, as a locator has no
`name` field.
- The remaining entries become the entries of `levels`, each with its `ref`
renamed to `data` and its `downsampling_transformations` unchanged.
- A multiscale with no other entries becomes `"levels": []`.
- A multiscale with an entry whose `scale` has a component smaller than 1 has no
equivalent in `levels`, which describes downsampled copies only.
- The other fields, and the references to the node in collections, keep their
meaning, but the `type` of every node reference to the multiscale changes to
`image` too, as it must match the type of the node it references.

The reverse conversion of an `image` is also metadata-only if the `image` was
stored with an enclosing group.

Otherwise, the `image` node is NOT backwards compatible, as acceptance of this
RFC means the `multiscale` node would no longer be a valid OME-Zarr.

Storing an image on a Zarr array is mostly additive: images stored in groups
remain valid, and nothing requires a writer to use arrays.
However, a reader that does not support the array form cannot open an image
stored on an array (see [Implementation](#implementation)).

## Testing

As part of the changes to the OME-Zarr specification, JSON schemas will be
provided for the `image` node and its `levels`, replacing those of the
`multiscale` node, and for the `image` node as the content of a metadata
document stored on a Zarr array.
These schemas can validate the structure of the metadata.
They cannot check:

- that the Zarr arrays located by `data` and by the level objects have the same
data type and number of dimensions,
- that the `scale` of a level object has no component smaller than 1
(implementations are not required to verify this either),
- that locators resolve to what the field requires, e.g. that `data` locates a
Zarr array and not a declaration, and that the `data` of an image stored on a
Zarr array locates that array.

Checking these requires a validator that reads the Zarr hierarchy, e.g. oztest.

Public example datasets will be provided that conform to the proposed
specification, for implementations to check their compatibility with:

- a single-resolution image stored on a Zarr array,
- a single-resolution image stored in a Zarr group,
- an image with other resolutions stored in a Zarr group,
- an image stored on a Zarr array with other resolutions stored beside it.
