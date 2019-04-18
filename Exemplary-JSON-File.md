# Exemplary JSON file for privacy settings

AVARE-App stores the privacy settings in a JSON file that is written by AVARE-Manager and read by AVARE-Box. The following shows an example of the data structure for reference.



```json
{
    "categories": [
        {
            "_id": 1,
            "name": "Soziale Netzwerke und Kommunikation",
            "settings": {
                "camera": {
                    "status": "blocked", //"enabled", "filtered" (Gesichter ausblenden)
                    "blockSettings": { 
                       "blockStatus": "hard" // "softBlackPicture", "softNeutralPicture" (initial "hard" - Plugin entscheidet, ob hard oder soft, und für soft ob schwarzes Bild oder neutrales)
                    }
                },
                "mic": {
                    "status": "enabled" //"blocked"
                    "blockSettings": {
                       "blockStatus": "hard" // "softEmptyNoise" "softSignalNoise"
                    }
                },
                "location": {
                    "status": "filtered",
                    "blockSettings": {
                        "blockTime": "2018-06-14T15:05:30",
                        "duration": 3600
                    },
                    "filterSettings": {
                        "distance": 50
                    }
                },
                //sensors
                "environment": "blocked",
                "movement": "blocked",
                "body": "blocked",
                //data transfer
                "internet": {
                    "status": "blocked",
                    "blockSettings": {
                        "blockTime": "2018-06-14T15:05:30",
                        "duration": 3600
                    },
                    "filterSettings": {
                        "filterIP": [
                            "192.160.1.1",
                            "123.456.7.8"
                        ]
                    }
                },
                "bluetooth": "enabled",
                "nfc": "blocked",
                "calls": "enabled",
                "sms": "blocked",
                "contacts": {
                    "status": "filtered",
                    "filterSettings": {
                        "horizontal": [
                            "LOOKUP_KEY_1",//IDs von Adressbucheinträgen die FREIGEGEBEN WERDEN SOLLEN, entspricht CONTACT_ID, d.h. ID des Eintrags in der contacts-Tabelle
                        ],
                        "vertical": [
                            "GIVEN_NAME", //Spaltenbezeichner von freigegebenen Spalten, siehe Liste unten
                            "FAMILY_NAME"
                        ]
                    }
                },
                "calendar": {
                    "status": "blocked",
                    "filterSettings": {
                        "horizontal": [
                            {"id": "", "sync-id": "abc"}, {"id": "123", "sync-id": "12345"} //developer.android.com/reference/android/provider/CalendarContract.Calendars (freigegebene Kalender)
                        ],
                        "vertical": [ "LOCATION", "ORGANIZER" ] // (freigegebene Felder, siehe Liste unten)
                    }
                },
                "accounts": "filtered",
                "storage": "filtered",
                "identity": "blocked",
                "smsHistory": "blocked",
                "mmsHistory": "blocked",
                "callsHistory": "blocked"
            }
        } // weitere kategorien

    ],

    "apps": [
        {
            "_id": "com.whatsapp", // App Package Name
            "category_id": 2,
            "settings": {
               

                
                "camera": {
                    "status": "blocked"
                },
                "mic": {
                    "status": "enabled"
                },
                "location": {
                    "status": "filtered", // inherit falls Einstellungen von Kategorie übernommen werden sollen
                    "blockSettings": {
                        "blockTime": "2018-06-14T15:05:30",
                        "duration": 3600
                    },
                    "filterSettings": {
                        "distance": 50
                    }
                },
                "environment": "blocked",
                "movement": "blocked",
                "body": "blocked",
                "internet": {
                    "status": "blocked",
                    "blockSettings": {
                        "blockTime": "2018-06-14T15:05:30",
                        "duration": 3600
                    },
                    "filterSettings": {
                        "filterIP": [
                            "192.160.1.1",
                            "123.456.7.8"
                        ]
                    }
                },
                "bluetooth": "enabled",
                "nfc": "blocked",
                "calls": "enabled",
                "sms": "blocked",
                "contacts": {
                    "status": "filtered",
                    "filterSettings": {
                        "horizontal": [
                            "LOOKUP_KEY_1",
                        ],
                        "vertical": [
                            "GIVEN_NAME",
                            "ORGANIZATION"
                        ]
                    }
                },
                "calendar": {
                    "status": "blocked",
                    "filterSettings": {
                        "horizontal": [
                            "id1", "id", //CalendarContract.Calendars._ID or _SYNC_ID? (nicht immer verfügbar) https://developer.android.com/reference/android/provider/CalendarContract.Calendars
                        ] 
                    }
                },
                "accounts": "filtered",
                "storage": "filtered",
                "identity": "blocked",
                "smsHistory": "blocked",
                "mmsHistory": "blocked",
                "callsHistory": "blocked"
            }
        },
        {} // weitere apps
    ]
}
```

Liste von möglichen Einträgen für vertikalen Kontaktfilter, basierend auf FZI-Vorschlag von Adressbuch-Feldern in Android 9:
```json
          fields: [
        {
          // see https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.StructuredName
          _id: "GIVEN_NAME",
          description:  "Vorname"
        },
        {
          // see https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.StructuredName
          _id: "FAMILY_NAME",
          description: "Nachname"
        },
        {
          // see https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.StructuredName
          _id: "TYPE_BIRTHDAY",
          description: "Geburtsdatum"
        },
        {
          // see https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Photo
          _id: "PHOTO",
          description: "Foto",
        },
        {
          // see https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Organization
          _id: "ORGANIZATION",
          description: "Unternehmen",
        },
        {
          // see https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Phone
          _id: "PHONE.TYPE_MOBILE",
          description: "Telefon – Mobil",
        },
        {
          // see https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Phone
          _id: "PHONE.TYPE_HOME",
          description: "Telefon – Privat",
        },
        {
          // see https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Phone
          _id: "PHONE.TYPE_WORK",
          description: "Telefon – Geschäftlich",
        },
        {
          // https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Email
          _id: "EMAIL.TYPE_HOME",
          description: "E-Mail – Privat",
        },
        {
          // https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Email
          _id: "EMAIL.TYPE_WORK",
          description: "E-Mail – Geschäftlich",
        },
        {
          // https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.StructuredPostal
          _id: "STREET",
          description: "Straße",
        },
        {
          // https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.StructuredPostal
          _id: "POSTCODE",
          description: "Postleitzahl",
        },
        {
          // https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.StructuredPostal
          _id: "CITY",
          description: "Stadt",
        },
        {
          // https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.StructuredPostal
          _id: "COUNTRY",
          description: "Land",
        },
        {
          // https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.StructuredPostal
          _id: "IM.PROTOCOL_SKYPE",
          description: "Chat – Skype",
        },
        {
          // https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.StructuredPostal
          _id: "IM.PROTOCOL_ICQ",
          description: "Chat – ICQ",
        },
        {
          // https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Website
          _id: "WEBSITE",
          description: "Webseite",
        },
        {

          // https://developer.android.com/reference/android/provider/ContactsContract.CommonDataKinds.Note
          _id: "NOTE",
          description: "Notizen"
        }
      ]
```

Liste von Vorschlägen für vertikalen Kalenderfilter, basierend auf https://developer.android.com/reference/android/provider/CalendarContract.Events (ad-hoc Vorschlag)

```json
          fields: [
        {
          _id: "ORGANIZER",
          description:  "Organisator"
        },
        {
          _id: "TITLE",
          description: "Titel"
        },
        {
          _id: "EVENT_LOCATION",
          description: "Ort"
        },
        {
          _id: "DESCRIPTION",
          description: "Beschreibung",
        },
        {
          _id: "DTSTART",
          description: "Start",
        },
        {
          _id: "DTEND",
          description: "Ende",
        },
        {
          _id: "DURATION",
          description: "Dauer",
        },

      ]
```