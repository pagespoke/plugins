{
  "sections": [
    {
      "type": "welcome",
      "what": "A greeting, usually the first section.",
      "fields": [
        {
          "field": "heading",
          "required": true,
          "what": "The section's heading. Our styles already show the business's name large right above it, so write what the business is, such as Plumber in Sampleton, or a greeting, and never only the name.",
          "takes": "text of at most 120 characters"
        },
        {
          "field": "text",
          "required": false,
          "what": "Plain text. An empty line starts a new paragraph.",
          "takes": "text of at most 3000 characters"
        },
        {
          "field": "photo",
          "required": false,
          "what": "One of the site's photos. add_photo adds one.",
          "takes": "an object with these fields: id, alt"
        },
        {
          "field": "photo.id",
          "required": true,
          "what": "The photo's ID from add_photo or get_site, such as photo-3.",
          "takes": "text of at most 120 characters"
        },
        {
          "field": "photo.alt",
          "required": true,
          "what": "What the photo shows, in words, for people who can't see it. The description from add_photo or get_site fits.",
          "takes": "text of at most 120 characters"
        }
      ]
    },
    {
      "type": "about",
      "what": "The story of the business.",
      "fields": [
        {
          "field": "heading",
          "required": true,
          "what": "The section's heading.",
          "takes": "text of at most 120 characters"
        },
        {
          "field": "text",
          "required": true,
          "what": "Plain text. An empty line starts a new paragraph.",
          "takes": "text of at most 3000 characters"
        },
        {
          "field": "photo",
          "required": false,
          "what": "One of the site's photos. add_photo adds one.",
          "takes": "an object with these fields: id, alt"
        },
        {
          "field": "photo.id",
          "required": true,
          "what": "The photo's ID from add_photo or get_site, such as photo-3.",
          "takes": "text of at most 120 characters"
        },
        {
          "field": "photo.alt",
          "required": true,
          "what": "What the photo shows, in words, for people who can't see it. The description from add_photo or get_site fits.",
          "takes": "text of at most 120 characters"
        }
      ]
    },
    {
      "type": "menu",
      "what": "What the business offers and what it costs: a menu, a price list or a list of services.",
      "fields": [
        {
          "field": "heading",
          "required": true,
          "what": "The section's heading.",
          "takes": "text of at most 120 characters"
        },
        {
          "field": "groups",
          "required": true,
          "what": "Groups of dishes, goods or services.",
          "takes": "a list of at most 12"
        },
        {
          "field": "groups[].name",
          "required": false,
          "what": "The group's name, such as Drinks.",
          "takes": "text of at most 120 characters"
        },
        {
          "field": "groups[].items",
          "required": true,
          "what": "What is in the group. All groups together hold at most 100.",
          "takes": "a list"
        },
        {
          "field": "groups[].items[].name",
          "required": true,
          "what": "What it is called.",
          "takes": "text of at most 120 characters"
        },
        {
          "field": "groups[].items[].description",
          "required": false,
          "what": "More about it, as plain text.",
          "takes": "text of at most 3000 characters"
        },
        {
          "field": "groups[].items[].price",
          "required": false,
          "what": "Its price, written the way visitors should see it.",
          "takes": "text of at most 120 characters"
        }
      ]
    },
    {
      "type": "hours",
      "what": "The opening hours. The page shows them from business.hours, so don't repeat them in any section's text.",
      "fields": [
        {
          "field": "heading",
          "required": true,
          "what": "The section's heading.",
          "takes": "text of at most 120 characters"
        }
      ]
    },
    {
      "type": "gallery",
      "what": "Several photos under one heading.",
      "fields": [
        {
          "field": "heading",
          "required": true,
          "what": "The section's heading.",
          "takes": "text of at most 120 characters"
        },
        {
          "field": "photos",
          "required": true,
          "what": "The photos, from top to bottom.",
          "takes": "a list of at most 24"
        },
        {
          "field": "photos[].id",
          "required": true,
          "what": "The photo's ID from add_photo or get_site, such as photo-3.",
          "takes": "text of at most 120 characters"
        },
        {
          "field": "photos[].alt",
          "required": true,
          "what": "What the photo shows, in words, for people who can't see it. The description from add_photo or get_site fits.",
          "takes": "text of at most 120 characters"
        }
      ]
    },
    {
      "type": "contact",
      "what": "How to reach the business. The page shows the phone, WhatsApp, email and address from business, so don't repeat them in this or any other section's text.",
      "fields": [
        {
          "field": "heading",
          "required": true,
          "what": "The section's heading.",
          "takes": "text of at most 120 characters"
        },
        {
          "field": "text",
          "required": false,
          "what": "Plain text. An empty line starts a new paragraph.",
          "takes": "text of at most 3000 characters"
        }
      ]
    }
  ],
  "extra": {
    "what": "Content that no section fits, such as three packages side by side. Use a section first when one fits. extra holds each part under its name. Use a short name such as packages: small letters a to z, digits and _, starting with a letter, and at most 30 characters. A site can have 12 parts, with 24 photos in all of them together. Our styles don't show a part. Only a design of the owner's own does, with places such as {{#extra.packages}}.",
    "fields": [
      {
        "field": "heading",
        "required": true,
        "what": "The part's heading.",
        "takes": "text of at most 120 characters"
      },
      {
        "field": "text",
        "required": false,
        "what": "Plain text. An empty line starts a new paragraph.",
        "takes": "text of at most 3000 characters"
      },
      {
        "field": "entries",
        "required": false,
        "what": "What stands side by side or in a list, such as three packages.",
        "takes": "a list of at most 24"
      },
      {
        "field": "entries[].name",
        "required": true,
        "what": "What it is called.",
        "takes": "text of at most 120 characters"
      },
      {
        "field": "entries[].price",
        "required": false,
        "what": "Its price, written the way visitors should see it.",
        "takes": "text of at most 120 characters"
      },
      {
        "field": "entries[].description",
        "required": false,
        "what": "More about it, as plain text.",
        "takes": "text of at most 3000 characters"
      },
      {
        "field": "entries[].points",
        "required": false,
        "what": "Short lines, such as what it includes.",
        "takes": "a list of at most 12, each text of at most 120 characters"
      },
      {
        "field": "entries[].photo",
        "required": false,
        "what": "One of the site's photos. add_photo adds one.",
        "takes": "an object with these fields: id, alt"
      },
      {
        "field": "entries[].photo.id",
        "required": true,
        "what": "The photo's ID from add_photo or get_site, such as photo-3.",
        "takes": "text of at most 120 characters"
      },
      {
        "field": "entries[].photo.alt",
        "required": true,
        "what": "What the photo shows, in words, for people who can't see it. The description from add_photo or get_site fits.",
        "takes": "text of at most 120 characters"
      }
    ]
  },
  "styles": [
    {
      "style": "little-box",
      "what": "The whole page is one small painted box, and each section is a white pane set into it. Round corners and big rounded letters make it friendly and playful.",
      "colours": [
        "red",
        "blue"
      ]
    },
    {
      "style": "shop-sign",
      "what": "The business's name is painted big across the top in golden letters, like the sign above an old shop front, and the page runs down in full-width bands. It is traditional and bold.",
      "colours": [
        "red",
        "green"
      ]
    },
    {
      "style": "one-ink",
      "what": "Everything is printed in one ink on tinted paper, photos too, with tabs like those of an address book. It is calm, clear and a little unusual.",
      "colours": [
        "red",
        "blue"
      ]
    }
  ],
  "photos": "Once the site has a first draft, add_photo saves a photo that the owner shared in the chat and gives its ID. change_draft then puts it on the page: as the photo of a section, in the gallery, or as fields.search.photo for shared links. JPEG, PNG, WebP and HEIC photos of up to 20 MB, 12,000 pixels a side and 100 megapixels work.",
  "not_yet": [
    "A photo can't be cropped, edited or deleted. change_draft can take it off the page.",
    "A site has one page, and each type of section is used at most once."
  ],
  "example": {
    "format": 1,
    "language": "en",
    "look": {
      "style": "little-box",
      "colour": "red"
    },
    "business": {
      "name": "The Copper Pot",
      "phone": "+441632960789",
      "hours": {
        "monday": [],
        "tuesday": [
          {
            "opens": "09:00",
            "closes": "17:00"
          }
        ],
        "wednesday": [
          {
            "opens": "09:00",
            "closes": "17:00"
          }
        ],
        "thursday": [
          {
            "opens": "09:00",
            "closes": "17:00"
          }
        ],
        "friday": [
          {
            "opens": "09:00",
            "closes": "17:00"
          }
        ],
        "saturday": [
          {
            "opens": "09:00",
            "closes": "17:00"
          }
        ],
        "sunday": []
      }
    },
    "search": {
      "title": "The Copper Pot, a café in Sampleton",
      "description": "Breakfast, lunch and good coffee in the middle of Sampleton."
    },
    "sections": [
      {
        "type": "welcome",
        "heading": "Good coffee, all day",
        "text": "Come in and sit down."
      },
      {
        "type": "menu",
        "heading": "Menu",
        "groups": [
          {
            "name": "Drinks",
            "items": [
              {
                "name": "Flat white",
                "price": "3.20"
              }
            ]
          }
        ]
      },
      {
        "type": "hours",
        "heading": "Opening hours"
      },
      {
        "type": "contact",
        "heading": "Call us"
      }
    ]
  }
}
