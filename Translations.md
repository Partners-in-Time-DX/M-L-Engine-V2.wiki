---
title: Translations
description: How localisation is handled in the M&L Engine
published: true
date: 2024-06-15T15:28:14.661Z
tags: 
editor: markdown
dateCreated: 2024-06-15T15:28:14.661Z
---

# String Translation Table
Localisation is handled through string tables. At the time of writing, the current languages that are supported are:

-  **English** (en)
-  **French** (fr)
-  **German** (dr)
-  **Italian** (it)
-  **Spanish** (es)
-  **Spanish** (Spain) (es-ES)

> It is possible to add new languages. To do so you will need to create a new locale asset by generating it with the **Locale Generator** window. Click [here](https://docs.unity3d.com/Packages/com.unity.localization@0.4/manual/index.html) for more details.
{.is-info}

# Working with the String Translation Table

To work with the existing string translation table and add new entries you must:
1. Navigate to Assets/Localisation/Tables and select the **StringTranslations.asset** file.
2. Click the **Open in Table Editor** button.
3. Scroll all the way down to the bottom and click **Add New Entry**. Name that entry appropriately.
4. Fill out each column with the appropriate sentence in whatever language is necessary.

# Using your new String Translation entry in game
**TO DO**

