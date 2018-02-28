```javascript
{
  "contentLanguages": [
    {
      "id":1,
      "name": "Italiano",
      "isoCode": "it",
      "isDefault": false
    },
    {
      "id":2,
      "name": "Inglese",
      "isoCode": "en",
      "isDefault": true
    },
    {
      "id":3,
      "name": "Francese",
      "isoCode": "fr",
      "isDefault": false
    }
  ],
  "pages": [
    {
      "path": "dashboard",
      "type": "dashboard",
      "params": {
        "menu": {
          "title": "Dashboard",
          "icon": "ion-android-home",
          "breadcrumbLevel": 1,
          "sidebar": true,
          "selected": false,
          "expanded": false,
          "order": 0
        },
        "components": [
          {
            "type": "simpleStats",
            "config": {
              "items": [
                {
                  "title": "Totale utenti",
                  "stats": "/devices/stats/total",
                  "icon": "fa fa-users",
                  "class": "col-sm-12"
                }
              ]
            }
          },
          {
            "type": "doughnutChart",
            "config": {
              "id": "x",
              "title": "Utenti per zone - commerciali",
              "data": "zone/stats/COMM"
            }
          },
          {
            "type": "doughnutChart",
            "config": {
              "id": "y",
              "title": "Utenti per zone - privati",
              "data": "zone/stats/PRIV"
            }
          }
        ]
      }
    },
    {
      "type": "group",
      "params": {
        "menu": {
          "title": "Castelli",
          "sidebar": true,
          "icon": "fa fa-fort-awesome",
          "selected": "false",
          "order": 100
        }
      },
      "children": [
        {
          "path": "castelli/list",
          "type": "list",
          "params": {
            "menu": {
              "title": "Lista castelli",
              "sidebar": true,
              "breadcrumbLevel": 1
            },
            "api": {
              "endpoint": "castelli/list",
              "sortEndpoint": "castelli/sort"
            },
            "table": {
              "enableDrag": true,
              "messages": {
                "dragError": "Errore durante l'ordinamento",
                "noData": "Nessun castello trovato",
                "delete": {
                  "modalTitle": "Eliminazione castello ",
                  "modalBody": "Sei sicuro?",
                  "modalConfirm": "Conferma",
                  "modalDismiss": "Annulla",
                  "success": "Castello eliminato correttamente",
                  "fail": "Errore durante l'eliminazione"
                }
              },
              "actions": {
                "position": "right",
                "delete": {
                  "enable": true
                },
                "edit": {
                  "enable": true,
                  "path": "castelli/edit/:id/:title",
                  "titleField": "nome"
                },
                "add": {
                  "enable": true,
                  "path": "castelli/create"
                },
                "columnTitle": "Azioni"
              },
              "columns": {
                "id": {
                  "title": "ID",
                  "type": "number",
                  "width": "10%",
                  "sort": false
                },
                "logo": {
                  "title": "Logo",
                  "type": "image",
                  "width": "20%",
                  "filter": false,
                  "sort": false
                },
                "nome": {
                  "title": "Nome",
                  "type": "string",
                  "sort": false
                },
                "codice": {
                  "title": "Codice",
                  "type": "string",
                  "sort": false
                }
              }
            }
          }
        },
        {
          "path": "castelli/create",
          "type": "form",
          "params": {
            "menu": {
              "title": "Nuovo castello",
              "breadcrumbLevel": 1,
              "sidebar": true
            },
            "forms": [
              {
                "api": {
                  "endpoint": "castelli/create"
                },
                "confirm": true,
                "submit": {
                  "label": "Salva",
                  "redirectAfter": "castelli/list"
                },
                "messages": {
                  "modalTitle": "Crea castello",
                  "modalBody": "Sei sicuro?",
                  "modalConfirm": "Conferma",
                  "modalDismiss": "Annulla",
                  "success": "Castello creato correttamente",
                  "fail": "Errore durante la creazione"
                },
                "fields": {
                  "en":[
                    {
                      "key": "nome",
                      "type": "text",
                      "label": "Nome (it)",
                      "validators": {
                        "required": true
                      }
                    },
                    {
                      "key": "immagine",
                      "type": "file",
                      "label": "Logo (it)",
                      "options": {
                        "api": {
                          "upload": "documenti/upload?container=news_images",
                          "delete": "documenti"
                        },
                        "allowedContentTypes": [
                          ".png",
                          ".jpg",
                          ".jpeg"
                        ]
                      }
                    }
                    ],
                  "it":[
                    {
                      "key": "nome",
                      "type": "text",
                      "label": "Nome (en)"
                    },
                    {
                      "key": "immagine",
                      "type": "file",
                      "label": "Logo (en)",
                      "options": {
                        "api": {
                          "upload": "documenti/upload?container=news_images",
                          "delete": "documenti"
                        },
                        "allowedContentTypes": [
                          ".png",
                          ".jpg",
                          ".jpeg"
                        ]
                      }
                    }
                  ],
                  "base":[
                    {
                      "key": "codice",
                      "type": "text",
                      "label": "Codice",
                      "validators": {
                        "required": true
                      }
                    },
                    {
                      "type": "select",
                      "key": "aziendaId",
                      "label": "Seleziona azienda",
                      "placeholder": "Nessun azienda selezionata",
                      "class": "col-sm-12",
                      "options": "aziende/select/options"
                    },
                    {
                      "type": "lat_lng",
                      "lng": {
                        "label": "Longitude",
                        "key": "longitude"
                      },
                      "lat": {
                        "label": "Latitude",
                        "key": "latitude"
                      },
                      "validators": {
                        "required": true
                      }
                    }
                  ]
                }
              }
            ]
          }
        },
        {
          "path": "castelli/edit/:id/:title",
          "type": "form",
          "params": {
            "menu": {
              "title": "",
              "breadcrumbLevel": 2,
              "sidebar": false
            },
            "api": {
              "endpoint": "castelli/edit",
              "filter": "{\"include\": \"immagine\"}"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Salva",
                  "redirectAfter": "castelli/list"
                }
              },
              "messages": {
                "modalTitle": "Modifica castello",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Castello modificato correttamente",
                "fail": "Errore durante la modifica"
              },
              "fields": [
                {
                  "key": "nome",
                  "type": "text",
                  "label": "Nome",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "codice",
                  "type": "text",
                  "label": "Codice",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "type": "select",
                  "key": "aziendaId",
                  "label": "Seleziona azienda",
                  "placeholder": "Nessun azienda selezionata",
                  "class": "col-sm-12",
                  "values": "aziende/select/options"
                },
                {
                  "key": "immagine",
                  "type": "file",
                  "label": "Logo",
                  "options": {
                    "api": {
                      "upload": "documenti/upload?container=castelli_images",
                      "delete": "documenti"
                    },
                    "multiple": false,
                    "labels": {
                      "dragDrop": "Drag & Drop",
                      "select": "oppure seleziona l'immagine",
                      "uploadedFiles": "Logo"
                    }
                  }
                }
              ]
            }
          }
        }
      ]
    },
    {
      "type": "group",
      "params": {
        "menu": {
          "title": "Zone",
          "sidebar": true,
          "icon": "fa fa-map-marker",
          "selected": "false",
          "order": 200
        }
      },
      "children": [
        {
          "path": "zone/list",
          "type": "list",
          "params": {
            "menu": {
              "title": "Lista zone",
              "sidebar": true,
              "breadcrumbLevel": 1
            },
            "api": {
              "endpoint": "zone"
            },
            "table": {
              "messages": {
                "noData": "Nessuna zona trovata",
                "delete": {
                  "modalTitle": "Eliminazione zona ",
                  "modalBody": "Sei sicuro?",
                  "modalConfirm": "Conferma",
                  "modalDismiss": "Annulla",
                  "success": "Zona eliminata correttamente",
                  "fail": "Errore durante l'eliminazione"
                }
              },
              "actions": {
                "position": "right",
                "delete": {
                  "enable": true
                },
                "edit": {
                  "enable": true,
                  "path": "zone/edit/:id/:title",
                  "titleField": "codice"
                },
                "add": {
                  "enable": true,
                  "path": "zone/create"
                },
                "custom": {
                  "enable": true,
                  "path": "zone/:id/:title/calendario",
                  "titleField": "codice",
                  "style": {
                    "icon": "fa-calendar",
                    "button": "btn-info"
                  }
                },
                "columnTitle": "Azioni"
              },
              "columns": {
                "id": {
                  "title": "ID",
                  "type": "number",
                  "width": "10%"
                },
                "nome": {
                  "title": "Nome",
                  "type": "string"
                },
                "codice": {
                  "title": "Codice",
                  "type": "string"
                }
              }
            }
          }
        },
        {
          "path": "zone/create",
          "type": "form",
          "params": {
            "menu": {
              "title": "Nuova zona",
              "breadcrumbLevel": 1,
              "sidebar": true
            },
            "api": {
              "endpoint": "zone"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Salva",
                  "redirectAfter": "zone/list"
                }
              },
              "messages": {
                "modalTitle": "Crea zona",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Zona creata correttamente",
                "fail": "Errore durante la creazione"
              },
              "fields": [
                {
                  "key": "nome",
                  "type": "text",
                  "label": "Nome",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "codice",
                  "type": "text",
                  "label": "Codice",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "type": "select",
                  "key": "castelloId",
                  "label": "Seleziona castello di appartenenza",
                  "placeholder": "Nessun castello selezionato",
                  "values": "castelli/select/options",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "type": "select",
                  "key": "typeId",
                  "label": "Seleziona tipo",
                  "placeholder": "Nessun tipo selezionato",
                  "values": "zonaTypes/select/options",
                  "validators": {
                    "required": true
                  }
                }
              ]
            }
          }
        },
        {
          "path": "zone/edit/:id/:title",
          "type": "form",
          "params": {
            "menu": {
              "title": "Modifica zona:",
              "breadcrumbLevel": 2,
              "sidebar": false
            },
            "api": {
              "endpoint": "zone"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Salva",
                  "redirectAfter": "zone/list"
                }
              },
              "messages": {
                "modalTitle": "Modifica zona",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Zona modificata correttamente",
                "fail": "Errore durante la modifica"
              },
              "buttons": [
                {
                  "class": "btn-info",
                  "icon": "fa-calendar",
                  "content": "Modifica calendario",
                  "redirectTo": "zone/:id/:title/calendario",
                  "titleField": "codice"
                }
              ],
              "fields": [
                {
                  "key": "nome",
                  "type": "text",
                  "label": "Nome",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "codice",
                  "type": "text",
                  "label": "Codice",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "type": "select",
                  "key": "castelloId",
                  "label": "Seleziona castello di appartenenza",
                  "placeholder": "Nessun castello selezionato",
                  "values": "castelli/select/options",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "type": "select",
                  "key": "typeId",
                  "label": "Seleziona tipo",
                  "placeholder": "Nessun tipo selezionato",
                  "values": "zonaTypes/select/options",
                  "validators": {
                    "required": true
                  }
                }
              ]
            }
          }
        },
        {
          "path": "zone/:id/:title/calendario",
          "type": "form",
          "params": {
            "menu": {
              "title": "Modifica calendario:",
              "breadcrumbLevel": 3,
              "sidebar": false
            },
            "api": {
              "endpoint": "calendari/zona"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Salva calendario"
                }
              },
              "fields": [
                {
                  "options": {
                    "eventIcon": "fa fa-trash",
                    "labels": {
                      "previous": "Precedente",
                      "today": "Oggi",
                      "next": "Successivo",
                      "add": "Aggiungi",
                      "clear": "Rimuovi eventi per i giorni selezionati",
                      "confirm": "Conferma",
                      "dismiss": "Annulla"
                    },
                    "select": {
                      "multiple": true,
                      "placeholder": "Seleziona bidoni",
                      "values": "bidoni/select/options"
                    },
                    "eventColors": "bidoni/colors",
                    "eventKeys": {
                      "date": "giorno",
                      "id": "bidoneId"
                    }
                  },
                  "key": "calendario",
                  "type": "calendar"
                }
              ]
            }
          }
        }
      ]
    },
    {
      "type": "group",
      "params": {
        "menu": {
          "title": "Rifiuti",
          "sidebar": true,
          "icon": "fa fa-recycle",
          "selected": "false",
          "order": 200
        }
      },
      "children": [
        {
          "path": "rifiuti/list",
          "type": "list",
          "params": {
            "menu": {
              "title": "Lista rifiuti",
              "sidebar": true,
              "breadcrumbLevel": 1
            },
            "api": {
              "endpoint": "rifiuti"
            },
            "table": {
              "messages": {
                "noData": "Nessun rifiuto trovato",
                "delete": {
                  "modalTitle": "Eliminazione rifiuto ",
                  "modalBody": "Sei sicuro?",
                  "modalConfirm": "Conferma",
                  "modalDismiss": "Annulla",
                  "success": "Rifiuto eliminato correttamente",
                  "fail": "Errore durante l'eliminazione"
                }
              },
              "actions": {
                "position": "right",
                "delete": {
                  "enable": true
                },
                "edit": {
                  "enable": true,
                  "path": "rifiuti/edit/:id/:title",
                  "titleField": "nome"
                },
                "add": {
                  "enable": true,
                  "path": "rifiuti/create"
                },
                "columnTitle": "Azioni"
              },
              "columns": {
                "id": {
                  "title": "ID",
                  "type": "number",
                  "width": "10%"
                },
                "nome": {
                  "title": "Nome",
                  "type": "string"
                },
                "sottotitolo": {
                  "title": "Sottotitolo",
                  "type": "string"
                }
              }
            }
          }
        },
        {
          "path": "rifiuti/create",
          "type": "form",
          "params": {
            "menu": {
              "title": "Nuovo rifiuto",
              "breadcrumbLevel": 1,
              "sidebar": true
            },
            "api": {
              "endpoint": "rifiuti"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Salva",
                  "redirectAfter": "rifiuti/list"
                }
              },
              "messages": {
                "modalTitle": "Crea rifiuto",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Rifiuto creato correttamente",
                "fail": "Errore durante la creazione"
              },
              "fields": [
                {
                  "key": "nome",
                  "type": "text",
                  "label": "Nome",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "sottotitolo",
                  "type": "text",
                  "label": "Sottotitolo"
                },
                {
                  "type": "select",
                  "key": "bidoneId",
                  "label": "Seleziona bidone",
                  "placeholder": "Nessun bidone selezionato",
                  "values": "bidoni/select/options",
                  "validators": {
                    "required": true
                  }
                }
              ]
            }
          }
        },
        {
          "path": "rifiuti/edit/:id/:title",
          "type": "form",
          "params": {
            "menu": {
              "title": "",
              "breadcrumbLevel": 2,
              "sidebar": false
            },
            "api": {
              "endpoint": "rifiuti"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Salva",
                  "redirectAfter": "rifiuti/list"
                }
              },
              "messages": {
                "modalTitle": "Modifica rifiuto",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Rifiuto modificato correttamente",
                "fail": "Errore durante la modifica"
              },
              "fields": [
                {
                  "key": "nome",
                  "type": "text",
                  "label": "Nome",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "sottotitolo",
                  "type": "text",
                  "label": "Sottotitolo"
                },
                {
                  "type": "select",
                  "key": "bidoneId",
                  "label": "Seleziona bidone",
                  "placeholder": "Nessun bidone selezionato",
                  "values": "bidoni/select/options",
                  "validators": {
                    "required": true
                  }
                }
              ]
            }
          }
        }
      ]
    },
    {
      "type": "group",
      "params": {
        "menu": {
          "title": "Bidoni",
          "sidebar": true,
          "icon": "fa fa-trash",
          "selected": "false",
          "order": 200
        }
      },
      "children": [
        {
          "path": "bidoni/list",
          "type": "list",
          "params": {
            "menu": {
              "title": "Lista bidoni",
              "sidebar": true,
              "breadcrumbLevel": 1
            },
            "api": {
              "endpoint": "bidoni"
            },
            "table": {
              "messages": {
                "noData": "Nessun bidone trovato",
                "delete": {
                  "modalTitle": "Eliminazione bidone ",
                  "modalBody": "Sei sicuro?",
                  "modalConfirm": "Conferma",
                  "modalDismiss": "Annulla",
                  "success": "Bidone eliminato correttamente",
                  "fail": "Errore durante l'eliminazione"
                }
              },
              "actions": {
                "position": "right",
                "delete": {
                  "enable": true
                },
                "edit": {
                  "enable": true,
                  "path": "bidoni/edit/:id/:title",
                  "titleField": "nome"
                },
                "add": {
                  "enable": true,
                  "path": "bidoni/create"
                },
                "columnTitle": "Azioni"
              },
              "columns": {
                "id": {
                  "title": "ID",
                  "type": "number",
                  "width": "10%"
                },
                "colore": {
                  "title": "Colore",
                  "type": "color",
                  "width": "10%",
                  "filter": false
                },
                "nome": {
                  "title": "Nome",
                  "type": "string"
                }
              }
            }
          }
        },
        {
          "path": "bidoni/create",
          "type": "form",
          "params": {
            "menu": {
              "title": "Nuovo bidone",
              "breadcrumbLevel": 1,
              "sidebar": true
            },
            "api": {
              "endpoint": "bidoni"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Salva",
                  "redirectAfter": "bidoni/list"
                }
              },
              "messages": {
                "modalTitle": "Crea bidone",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Bidone creato correttamente",
                "fail": "Errore durante la creazione"
              },
              "fields": [
                {
                  "key": "nome",
                  "type": "text",
                  "label": "Nome",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "colore",
                  "type": "color",
                  "label": "Colore",
                  "validators": {
                    "required": true
                  }
                }
              ]
            }
          }
        },
        {
          "path": "bidoni/edit/:id/:title",
          "type": "form",
          "params": {
            "menu": {
              "title": "",
              "breadcrumbLevel": 2,
              "sidebar": false
            },
            "api": {
              "endpoint": "bidoni"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Salva",
                  "redirectAfter": "bidoni/list"
                }
              },
              "messages": {
                "modalTitle": "Modifica bidone",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Bidone modificato correttamente",
                "fail": "Errore durante la modifica"
              },
              "fields": [
                {
                  "key": "nome",
                  "type": "text",
                  "label": "Nome",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "colore",
                  "type": "color",
                  "label": "Colore",
                  "validators": {
                    "required": true
                  }
                }
              ]
            }
          }
        }
      ]
    },
    {
      "type": "group",
      "params": {
        "menu": {
          "title": "Notizie",
          "sidebar": true,
          "icon": "fa fa-newspaper-o",
          "selected": "false",
          "order": 300
        }
      },
      "children": [
        {
          "path": "notizie/list",
          "type": "list",
          "params": {
            "menu": {
              "title": "Lista notizie",
              "sidebar": true,
              "breadcrumbLevel": 1
            },
            "api": {
              "endpoint": "notizie"
            },
            "table": {
              "messages": {
                "noData": "Nessuna notizia trovata",
                "delete": {
                  "modalTitle": "Eliminazione notizia ",
                  "modalBody": "Sei sicuro?",
                  "modalConfirm": "Conferma",
                  "modalDismiss": "Annulla",
                  "success": "Notizia eliminato correttamente",
                  "fail": "Errore durante l'eliminazione"
                }
              },
              "actions": {
                "position": "right",
                "delete": {
                  "enable": true
                },
                "edit": {
                  "enable": true,
                  "path": "notizie/edit/:id"
                },
                "add": {
                  "enable": true,
                  "path": "notizie/create"
                },
                "columnTitle": "Azioni"
              },
              "columns": {
                "id": {
                  "title": "ID",
                  "type": "number",
                  "width": "10%"
                },
                "titolo": {
                  "title": "Titolo",
                  "type": "string"
                },
                "data": {
                  "title": "Data",
                  "type": "date",
                  "filter": false
                },
                "visible": {
                  "title": "Visibile",
                  "type": "boolean",
                  "sort": false
                }
              },
              "noDataMessage": "Nessuna notizia trovata"
            }
          }
        },
        {
          "path": "notizie/create",
          "type": "form",
          "params": {
            "menu": {
              "title": "Crea notizia",
              "sidebar": true,
              "breadcrumbLevel": 1
            },
            "api": {
              "endpoint": "notizie/create"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Salva",
                  "redirectAfter": "notizie/list"
                }
              },
              "messages": {
                "modalTitle": "Crea notizia",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Notizia creata correttamente",
                "fail": "Errore durante la creazione"
              },
              "fields": [
                {
                  "key": "titolo",
                  "type": "text",
                  "label": "Titolo",
                  "placeholder": "Titolo",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "type": "textarea",
                  "key": "testo",
                  "label": "Descrizione",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "type": "date",
                  "key": "data",
                  "options": {
                    "dateFormat": "dd/mm/yyyy"
                  },
                  "label": "Data",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "type": "url",
                  "key": "youtube",
                  "label": "Link youtube",
                  "placeholder": "Link youtube"
                },
                {
                  "key": "immagine",
                  "type": "file",
                  "label": "Immagine",
                  "options": {
                    "api": {
                      "upload": "documenti/upload?container=news_images",
                      "delete": "documenti"
                    },
                    "multiple": false,
                    "labels": {
                      "dragDrop": "Drag & Drop",
                      "select": "oppure seleziona l'immagine",
                      "uploadedFiles": "Immagine"
                    }
                  }
                },
                {
                  "type": "checkbox",
                  "key": "sendNotification",
                  "label": "Invia notifica push",
                  "checked": false,
                  "disabled": false
                }
              ]
            }
          }
        },
        {
          "path": "notizie/edit/:id",
          "type": "form",
          "params": {
            "menu": {
              "title": "Modifica notizia",
              "sidebar": false,
              "breadcrumbLevel": 2
            },
            "api": {
              "endpoint": "notizie/edit",
              "filter": "{\"include\": \"immagine\"}"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Salva",
                  "redirectAfter": "notizie/list"
                }
              },
              "messages": {
                "modalTitle": "Modifica notizia",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Notizia modificata correttamente",
                "fail": "Errore durante la modifica"
              },
              "fields": [
                {
                  "key": "titolo",
                  "type": "text",
                  "label": "Titolo",
                  "placeholder": "Titolo",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "type": "textarea",
                  "key": "testo",
                  "label": "Descrizione",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "type": "date",
                  "key": "data",
                  "options": {
                    "dateFormat": "dd/mm/yyyy"
                  },
                  "label": "Data",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "type": "url",
                  "key": "youtube",
                  "label": "Link youtube",
                  "placeholder": "Link youtube"
                },
                {
                  "key": "immagine",
                  "type": "file",
                  "label": "Immagine",
                  "options": {
                    "api": {
                      "upload": "documenti/upload?container=news_images",
                      "delete": "documenti"
                    },
                    "multiple": false,
                    "labels": {
                      "dragDrop": "Drag & Drop",
                      "select": "oppure seleziona l'immagine",
                      "uploadedFiles": "Immagine"
                    }
                  }
                },
                {
                  "type": "checkbox",
                  "key": "sendNotification",
                  "label": "Invia notifica push",
                  "checked": false,
                  "disabled": false
                }
              ]
            }
          }
        }
      ]
    },
    {
      "type": "group",
      "params": {
        "menu": {
          "title": "Aziende",
          "sidebar": true,
          "icon": "fa fa-industry",
          "selected": "false",
          "order": 400
        }
      },
      "children": [
        {
          "path": "aziende/list",
          "type": "list",
          "params": {
            "menu": {
              "title": "Lista aziende",
              "sidebar": true,
              "breadcrumbLevel": 1
            },
            "api": {
              "endpoint": "aziende"
            },
            "table": {
              "messages": {
                "noData": "Nessuna azienda trovata",
                "delete": {
                  "modalTitle": "Eliminazione azienda ",
                  "modalBody": "Sei sicuro?",
                  "modalConfirm": "Conferma",
                  "modalDismiss": "Annulla",
                  "success": "Azienda eliminata correttamente",
                  "fail": "Errore durante l'eliminazione"
                }
              },
              "actions": {
                "position": "right",
                "delete": {
                  "enable": true
                },
                "edit": {
                  "enable": true,
                  "path": "aziende/edit/:id"
                },
                "add": {
                  "enable": true,
                  "path": "aziende/create"
                },
                "columnTitle": "Azioni"
              },
              "columns": {
                "id": {
                  "title": "ID",
                  "type": "number",
                  "width": "10%"
                },
                "nome": {
                  "title": "Nome",
                  "type": "string"
                },
                "emailRifiutoFuoriPosto": {
                  "title": "Email rifiuto fuori posto",
                  "type": "string"
                },
                "emailSegnalazioneGenerale": {
                  "title": "Email segnalazione generale",
                  "type": "string"
                }
              }
            }
          }
        },
        {
          "path": "aziende/create",
          "type": "form",
          "params": {
            "menu": {
              "title": "Nuova azienda",
              "breadcrumbLevel": 1,
              "sidebar": true
            },
            "api": {
              "endpoint": "aziende"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Salva",
                  "redirectAfter": "aziende/list"
                }
              },
              "messages": {
                "modalTitle": "Creazione azienda",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Azienda creata correttamente",
                "fail": "Errore durante la creazione"
              },
              "fields": [
                {
                  "key": "nome",
                  "type": "text",
                  "label": "Nome",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "emailRifiutoFuoriPosto",
                  "type": "email",
                  "label": "Email rifiuto fuori posto",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "emailSegnalazioneGenerale",
                  "type": "email",
                  "label": "Email segnalazione generale",
                  "validators": {
                    "required": true
                  }
                }
              ]
            }
          }
        },
        {
          "path": "aziende/edit/:id",
          "type": "form",
          "params": {
            "menu": {
              "title": "Modifica azienda",
              "breadcrumbLevel": 2,
              "sidebar": false
            },
            "api": {
              "endpoint": "aziende"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Salva",
                  "redirectAfter": "aziende/list"
                }
              },
              "messages": {
                "modalTitle": "Modifica azienda",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Azienda modificata correttamente",
                "fail": "Errore durante la modificata"
              },
              "fields": [
                {
                  "key": "nome",
                  "type": "text",
                  "label": "Nome",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "emailRifiutoFuoriPosto",
                  "type": "email",
                  "label": "Email rifiuto fuori posto",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "emailSegnalazioneGenerale",
                  "type": "email",
                  "label": "Email segnalazione generale",
                  "validators": {
                    "required": true
                  }
                }
              ]
            }
          }
        }
      ]
    },
    {
      "type": "group",
      "params": {
        "menu": {
          "title": "Notifiche",
          "sidebar": true,
          "icon": "fa fa-bell",
          "selected": "false",
          "order": 500
        }
      },
      "children": [
        {
          "path": "notifiche/list",
          "type": "list",
          "params": {
            "menu": {
              "title": "Lista notifiche",
              "sidebar": true,
              "breadcrumbLevel": 1
            },
            "api": {
              "endpoint": "notifiche"
            },
            "table": {
              "messages": {
                "noData": "Nessuna notifica trovata",
                "delete": {
                  "modalTitle": "Eliminazione notifica ",
                  "modalBody": "Sei sicuro?",
                  "modalConfirm": "Conferma",
                  "modalDismiss": "Annulla",
                  "success": "Notifica eliminata correttamente",
                  "fail": "Errore durante l'eliminazione"
                }
              },
              "actions": {
                "position": "right",
                "delete": {
                  "enable": true
                },
                "edit": {
                  "enable": true,
                  "path": "notifiche/edit/:id"
                },
                "add": {
                  "enable": true,
                  "path": "notifiche/create"
                },
                "columnTitle": "Azioni"
              },
              "columns": {
                "id": {
                  "title": "ID",
                  "type": "number",
                  "width": "10%"
                },
                "testo": {
                  "title": "Testo",
                  "type": "string"
                },
                "generale": {
                  "title": "Generale",
                  "type": "boolean",
                  "sort": false
                }
              }
            }
          }
        },
        {
          "path": "notifiche/create",
          "type": "form",
          "params": {
            "menu": {
              "title": "Nuova notifica",
              "breadcrumbLevel": 1,
              "sidebar": true
            },
            "api": {
              "endpoint": "notifiche/create"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Invia notifica",
                  "redirectAfter": "notifiche/list"
                }
              },
              "messages": {
                "modalTitle": "Crea notifica",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Notifica creata correttamente",
                "fail": "Errore durante la creazione"
              },
              "fields": [
                {
                  "key": "testo",
                  "type": "textarea",
                  "label": "Testo notifica",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "zona",
                  "type": "list_details",
                  "placeholder": "Seleziona zone",
                  "label": "Zone",
                  "description": "Se nessuna zona viene selezionata, la notifica sarà generale",
                  "options": {
                    "noDataMessage": "Nessuna zona selezionata",
                    "actionsTitle": "Azioni",
                    "labels": {
                      "add": "Aggiungi zona",
                      "confirm": "Conferma",
                      "dismiss": "Annulla"
                    },
                    "columns": {
                      "id": {
                        "type": "number",
                        "title": "ID",
                        "filter": false
                      },
                      "nome": {
                        "type": "string",
                        "title": "Nome",
                        "filter": false
                      }
                    },
                    "values": "zone/select/options"
                  }
                }
              ]
            }
          }
        },
        {
          "path": "notifiche/edit/:id",
          "type": "form",
          "params": {
            "menu": {
              "title": "Modifica notifica",
              "breadcrumbLevel": 2,
              "sidebar": false
            },
            "api": {
              "endpoint": "notifiche",
              "filter": "{\"include\": \"zona\"}"
            },
            "form": {
              "options": {
                "submit": {
                  "label": "Invia notifica",
                  "redirectAfter": "notifiche/list"
                }
              },
              "messages": {
                "modalTitle": "Modifica notifica",
                "modalBody": "Sei sicuro?",
                "modalConfirm": "Conferma",
                "modalDismiss": "Annulla",
                "success": "Notifica modificata correttamente",
                "fail": "Errore durante la modifica"
              },
              "fields": [
                {
                  "key": "testo",
                  "type": "textarea",
                  "label": "Testo notifica",
                  "validators": {
                    "required": true
                  }
                },
                {
                  "key": "zona",
                  "type": "list_details",
                  "placeholder": "Seleziona zone",
                  "label": "Zone",
                  "description": "Se nessuna zona viene selezionata, la notifica sarà generale",
                  "options": {
                    "noDataMessage": "Nessuna zona selezionata",
                    "actionsTitle": "Azioni",
                    "labels": {
                      "add": "Aggiungi zona",
                      "confirm": "Conferma",
                      "dismiss": "Annulla"
                    },
                    "columns": {
                      "id": {
                        "type": "number",
                        "title": "ID",
                        "filter": false
                      },
                      "nome": {
                        "type": "string",
                        "title": "Nome",
                        "filter": false
                      }
                    },
                    "values": "zone/select/options"
                  }
                }
              ]
            }
          }
        }
      ]
    }
  ]
}
```
