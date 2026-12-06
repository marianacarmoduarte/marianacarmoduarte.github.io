---
# Leave the homepage title empty to use the site title
title: ''
date: 2022-10-24
type: landing

sections:
  - block: about.biography
    id: about
    content:
      title: 
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  - block: publications
    id: publications
    content:
      title: Publications
    design:
      columns: '1'
      view: citation
  - block: collection
    id: data
    content:
      title: Data
      filters:
        folders:
          - data
    design:
      columns: '2'
      view: compact
  - block: contact
    id: contact
    content:
      title: Contact
      # Contact (add or remove contact options as necessary)
      email: mariana.duarte@csic.es
      address:
        street: C/ Albasanz, 26-28
        city: Madrid
        region: 
        postcode: 28037
        country: Spain
        country_code: ES
      directions: 3A13
      # Automatically link email and phone or display as text?
      autolink: true
    design:
      columns: '2'
---
