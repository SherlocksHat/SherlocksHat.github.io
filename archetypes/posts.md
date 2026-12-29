---
title: "{{ replace .File.ContentBaseName "-" " " | humanize }}"
date: {{ .Date }}
slug: "{{ .File.ContentBaseName }}"
description: "One sentence saying what you found or argue."
area: product-ai   # product-ai or leadership
weight: 1          # lower numbers come first in the column
draft: true
---
