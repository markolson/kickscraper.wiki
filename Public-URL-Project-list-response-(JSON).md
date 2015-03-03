Lists of projects returned from the /discover public url (when formatted in json), return 20 projects at a time. They also return a total number of projects found for a specific search.

Here is an example response:

```json
{
    "projects": [{
        "id": 79763668,
        "name": "KUNG FURY",
        "blurb": "Kung Fury is a visually spectacular action comedy that\nhas it's foundation in 80s cop movies.",
        "goal": 200000.0,
        "pledged": 383414.12,
        "state": "live",
        "slug": "kung-fury",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1390664850,
        "state_changed_at": 1388072851,
        "created_at": 1387471196,
        "launched_at": 1388072850,
        "backers_count": 10836,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/801806/photo-full.jpg?1387996380",
            "ed": "https://s3.amazonaws.com/ksr/projects/801806/photo-ed.jpg?1387996380",
            "med": "https://s3.amazonaws.com/ksr/projects/801806/photo-med.jpg?1387996380",
            "little": "https://s3.amazonaws.com/ksr/projects/801806/photo-little.jpg?1387996380",
            "small": "https://s3.amazonaws.com/ksr/projects/801806/photo-small.jpg?1387996380",
            "thumb": "https://s3.amazonaws.com/ksr/projects/801806/photo-thumb.jpg?1387996380"
        },
        "creator": {
            "id": 86265331,
            "name": "Laser Unicorns",
            "slug": "kungfury",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/9074748/portait.thumb.jpg?1388007682",
                "small": "https://s3.amazonaws.com/ksr/avatars/9074748/portait.small.jpg?1388007682",
                "medium": "https://s3.amazonaws.com/ksr/avatars/9074748/portait.medium.jpg?1388007682"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/kungfury"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/86265331?signature=1388604470.0cfa1babe0e6dcf0480c155cd6e7a32717e7270f"
                }
            }
        },
        "location": {
            "id": 908519,
            "name": "Ume\u00e5",
            "slug": "umea-se",
            "short_name": "Ume\u00e5, Sweden",
            "displayable_name": "Ume\u00e5, Sweden",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/umea-se",
                    "location": "http://www.kickstarter.com/locations/umea-se"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590625.a0f2ca875c3a25f75722cbbff302047a7e272a35&woe_id=908519"
                }
            }
        },
        "category": {
            "id": 11,
            "name": "Film & Video",
            "slug": "film & video",
            "position": 6
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/kungfury/kung-fury"
            }
        }
    }, {
        "id": 128198632,
        "name": "Egg - the intelligent cat companion",
        "blurb": "This is not just another cat toy. Egg is a cat companion. It mimics and responds like a living animal.",
        "goal": 15000.0,
        "pledged": 33006.01,
        "state": "live",
        "slug": "egg-the-intelligent-cat-companion",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1390696591,
        "state_changed_at": 1388104591,
        "created_at": 1386386125,
        "launched_at": 1388104591,
        "backers_count": 940,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/787501/photo-full.jpg?1388086190",
            "ed": "https://s3.amazonaws.com/ksr/projects/787501/photo-ed.jpg?1388086190",
            "med": "https://s3.amazonaws.com/ksr/projects/787501/photo-med.jpg?1388086190",
            "little": "https://s3.amazonaws.com/ksr/projects/787501/photo-little.jpg?1388086190",
            "small": "https://s3.amazonaws.com/ksr/projects/787501/photo-small.jpg?1388086190",
            "thumb": "https://s3.amazonaws.com/ksr/projects/787501/photo-thumb.jpg?1388086190"
        },
        "creator": {
            "id": 1046165765,
            "name": "Jason O'Mara",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/2791695/0c341f6.thumb.jpg?1388357643",
                "small": "https://s3.amazonaws.com/ksr/avatars/2791695/0c341f6.small.jpg?1388357643",
                "medium": "https://s3.amazonaws.com/ksr/avatars/2791695/0c341f6.medium.jpg?1388357643"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/1046165765"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/1046165765?signature=1388604470.209ab88def0cc7be1799be33cd0b55801030a7c3"
                }
            }
        },
        "location": {
            "id": 2475687,
            "name": "Portland",
            "slug": "portland-or",
            "short_name": "Portland, OR",
            "displayable_name": "Portland, OR",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/portland-or",
                    "location": "http://www.kickstarter.com/locations/portland-or"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590624.4579460804cbd40655d38edaa56c9565ff3625b6&woe_id=2475687"
                }
            }
        },
        "category": {
            "id": 52,
            "name": "Hardware",
            "slug": "hardware",
            "position": 1,
            "parent_id": 16
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/1046165765/egg-the-intelligent-cat-companion"
            }
        }
    }, {
        "id": 1951890227,
        "name": "One Million Bicycle\u00ae Playing Cards Deck",
        "blurb": "One Million Bicycle\u00ae is the second deck on Elite's \"Premium Collection\" series. Limited Edition.",
        "goal": 15000.0,
        "pledged": 16191.0,
        "state": "live",
        "slug": "one-million-bicycle-playing-cards-deck",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1391038200,
        "state_changed_at": 1388446201,
        "created_at": 1387496415,
        "launched_at": 1388446200,
        "backers_count": 449,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/802406/photo-full.jpg?1387841561",
            "ed": "https://s3.amazonaws.com/ksr/projects/802406/photo-ed.jpg?1387841561",
            "med": "https://s3.amazonaws.com/ksr/projects/802406/photo-med.jpg?1387841561",
            "little": "https://s3.amazonaws.com/ksr/projects/802406/photo-little.jpg?1387841561",
            "small": "https://s3.amazonaws.com/ksr/projects/802406/photo-small.jpg?1387841561",
            "thumb": "https://s3.amazonaws.com/ksr/projects/802406/photo-thumb.jpg?1387841561"
        },
        "creator": {
            "id": 207654891,
            "name": "Elite Playing Cards",
            "slug": "elitecards",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/3830693/cardists2.thumb.jpg?1370475914",
                "small": "https://s3.amazonaws.com/ksr/avatars/3830693/cardists2.small.jpg?1370475914",
                "medium": "https://s3.amazonaws.com/ksr/avatars/3830693/cardists2.medium.jpg?1370475914"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/elitecards"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/207654891?signature=1388604470.03fe6e52f342c1fb59018ac54b7907ba86836c40"
                }
            }
        },
        "location": {
            "id": 2486340,
            "name": "Sacramento",
            "slug": "sacramento-ca",
            "short_name": "Sacramento, CA",
            "displayable_name": "Sacramento, CA",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/sacramento-ca",
                    "location": "http://www.kickstarter.com/locations/sacramento-ca"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590625.1acea5c9ef91e37fee4fa67c0c332961718feede&woe_id=2486340"
                }
            }
        },
        "category": {
            "id": 34,
            "name": "Tabletop Games",
            "slug": "tabletop games",
            "position": 1,
            "parent_id": 12
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/elitecards/one-million-bicycle-playing-cards-deck"
            }
        }
    }, {
        "id": 1444409174,
        "name": "Circuit Scribe: Draw Circuits Instantly",
        "blurb": "Circuit Scribe is a rollerball pen that writes with conductive silver ink.  It makes creating circuits as easy as doodling.",
        "goal": 85000.0,
        "pledged": 664327.16,
        "state": "live",
        "slug": "circuit-scribe-draw-circuits-instantly",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1388555940,
        "state_changed_at": 1384927347,
        "created_at": 1375804891,
        "launched_at": 1384927347,
        "backers_count": 12102,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/641120/photo-full.jpg?1387488729",
            "ed": "https://s3.amazonaws.com/ksr/projects/641120/photo-ed.jpg?1387488729",
            "med": "https://s3.amazonaws.com/ksr/projects/641120/photo-med.jpg?1387488729",
            "little": "https://s3.amazonaws.com/ksr/projects/641120/photo-little.jpg?1387488729",
            "small": "https://s3.amazonaws.com/ksr/projects/641120/photo-small.jpg?1387488729",
            "thumb": "https://s3.amazonaws.com/ksr/projects/641120/photo-thumb.jpg?1387488729"
        },
        "creator": {
            "id": 222710101,
            "name": "Electroninks Incorporated",
            "slug": "electroninks",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/6323230/KICKSTARTER_PROFILEPIC_02_01.thumb.jpg?1383839393",
                "small": "https://s3.amazonaws.com/ksr/avatars/6323230/KICKSTARTER_PROFILEPIC_02_01.small.jpg?1383839393",
                "medium": "https://s3.amazonaws.com/ksr/avatars/6323230/KICKSTARTER_PROFILEPIC_02_01.medium.jpg?1383839393"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/electroninks"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/222710101?signature=1388604470.7934ec01ba3ba1e218983f62943eb91eccd8403d"
                }
            }
        },
        "location": {
            "id": 2510436,
            "name": "Urbana",
            "slug": "urbana-il",
            "short_name": "Urbana, IL",
            "displayable_name": "Urbana, IL",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/urbana-il",
                    "location": "http://www.kickstarter.com/locations/urbana-il"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590625.ccac67b04f7c302a5f729e4677fe4f70fd9d36eb&woe_id=2510436"
                }
            }
        },
        "category": {
            "id": 52,
            "name": "Hardware",
            "slug": "hardware",
            "position": 1,
            "parent_id": 16
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/electroninks/circuit-scribe-draw-circuits-instantly"
            }
        }
    }, {
        "id": 831112799,
        "name": "Torso: amazing ultra-portable cables for iPhone and Android",
        "blurb": "Torso is an ultra-portable cable for iPhone and Android phones. It has a bendable wire skeleton and three legs. Torso is the new \"twig\"",
        "goal": 50000.0,
        "pledged": 12616.0,
        "state": "live",
        "slug": "torso-amazing-ultra-portable-cables-for-iphone-and",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1391216400,
        "state_changed_at": 1388367627,
        "created_at": 1387069439,
        "launched_at": 1388367625,
        "backers_count": 540,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/796636/photo-full.jpg?1387076145",
            "ed": "https://s3.amazonaws.com/ksr/projects/796636/photo-ed.jpg?1387076145",
            "med": "https://s3.amazonaws.com/ksr/projects/796636/photo-med.jpg?1387076145",
            "little": "https://s3.amazonaws.com/ksr/projects/796636/photo-little.jpg?1387076145",
            "small": "https://s3.amazonaws.com/ksr/projects/796636/photo-small.jpg?1387076145",
            "thumb": "https://s3.amazonaws.com/ksr/projects/796636/photo-thumb.jpg?1387076145"
        },
        "creator": {
            "id": 1171859847,
            "name": "Jason Hilbourne",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/414327/facebook-profile-photo.thumb.jpg?1334763839",
                "small": "https://s3.amazonaws.com/ksr/avatars/414327/facebook-profile-photo.small.jpg?1334763839",
                "medium": "https://s3.amazonaws.com/ksr/avatars/414327/facebook-profile-photo.medium.jpg?1334763839"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/1171859847"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/1171859847?signature=1388604470.5cbd405b3cb048068d70b67f5f0384ed8becdbc8"
                }
            }
        },
        "location": {
            "id": 2475687,
            "name": "Portland",
            "slug": "portland-or",
            "short_name": "Portland, OR",
            "displayable_name": "Portland, OR",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/portland-or",
                    "location": "http://www.kickstarter.com/locations/portland-or"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590624.4579460804cbd40655d38edaa56c9565ff3625b6&woe_id=2475687"
                }
            }
        },
        "category": {
            "id": 28,
            "name": "Product Design",
            "slug": "product design",
            "position": 3,
            "parent_id": 7
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/1171859847/torso-amazing-ultra-portable-cables-for-iphone-and"
            }
        }
    }, {
        "id": 141070471,
        "name": "MaxStone : iPhone your Camera",
        "blurb": "A wireless remote that let you control your DSLR camera through your iPhone (smartphone) + much more! Let's iPhone your Camera!",
        "goal": 50000.0,
        "pledged": 59808.02,
        "state": "live",
        "slug": "maxstone-iphone-your-camera",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1392909085,
        "state_changed_at": 1387725089,
        "created_at": 1385697997,
        "launched_at": 1387725085,
        "backers_count": 1399,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/778198/photo-full.jpg?1386776115",
            "ed": "https://s3.amazonaws.com/ksr/projects/778198/photo-ed.jpg?1386776115",
            "med": "https://s3.amazonaws.com/ksr/projects/778198/photo-med.jpg?1386776115",
            "little": "https://s3.amazonaws.com/ksr/projects/778198/photo-little.jpg?1386776115",
            "small": "https://s3.amazonaws.com/ksr/projects/778198/photo-small.jpg?1386776115",
            "thumb": "https://s3.amazonaws.com/ksr/projects/778198/photo-thumb.jpg?1386776115"
        },
        "creator": {
            "id": 702400282,
            "name": "MaxMax Inc.",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/7915213/gg.thumb.jpg?1386853388",
                "small": "https://s3.amazonaws.com/ksr/avatars/7915213/gg.small.jpg?1386853388",
                "medium": "https://s3.amazonaws.com/ksr/avatars/7915213/gg.medium.jpg?1386853388"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/702400282"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/702400282?signature=1388604470.25a805760852d737d12611f2291c897f9238ade6"
                }
            }
        },
        "location": {
            "id": 2352646,
            "name": "Albany",
            "slug": "albany-ny",
            "short_name": "Albany, NY",
            "displayable_name": "Albany, NY",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/albany-ny",
                    "location": "http://www.kickstarter.com/locations/albany-ny"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590625.19b7a5a50c721749978e6bbf7118c439be4bdd06&woe_id=2352646"
                }
            }
        },
        "category": {
            "id": 28,
            "name": "Product Design",
            "slug": "product design",
            "position": 3,
            "parent_id": 7
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/702400282/maxstone-iphone-your-camera"
            }
        }
    }, {
        "id": 1587924529,
        "name": "The Temperfect Mug: Coffee and Tea at The Perfect Temp",
        "blurb": "Never burn your mouth again. Enjoy your hot beverage for hours.",
        "goal": 23500.0,
        "pledged": 255774.01,
        "state": "live",
        "slug": "the-temperfect-mug-coffee-and-tea-at-the-perfect-t",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1388595600,
        "state_changed_at": 1385331974,
        "created_at": 1382621316,
        "launched_at": 1385331974,
        "backers_count": 4682,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/732316/photo-full.jpg?1388074891",
            "ed": "https://s3.amazonaws.com/ksr/projects/732316/photo-ed.jpg?1388074891",
            "med": "https://s3.amazonaws.com/ksr/projects/732316/photo-med.jpg?1388074891",
            "little": "https://s3.amazonaws.com/ksr/projects/732316/photo-little.jpg?1388074891",
            "small": "https://s3.amazonaws.com/ksr/projects/732316/photo-small.jpg?1388074891",
            "thumb": "https://s3.amazonaws.com/ksr/projects/732316/photo-thumb.jpg?1388074891"
        },
        "creator": {
            "id": 1328269481,
            "name": "dean verhoeven",
            "slug": "deandavidv",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/850851/DeanMug256.thumb.jpg?1382628443",
                "small": "https://s3.amazonaws.com/ksr/avatars/850851/DeanMug256.small.jpg?1382628443",
                "medium": "https://s3.amazonaws.com/ksr/avatars/850851/DeanMug256.medium.jpg?1382628443"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/deandavidv"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/1328269481?signature=1388604470.e71dccaebd02a6abdff41a4aa10e895797ebdf50"
                }
            }
        },
        "location": {
            "id": 2513225,
            "name": "Wake Forest",
            "slug": "wake-forest-nc",
            "short_name": "Wake Forest, NC",
            "displayable_name": "Wake Forest, NC",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/wake-forest-nc",
                    "location": "http://www.kickstarter.com/locations/wake-forest-nc"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590625.e9952566b15185fc6161df17dece9cf52569fb7c&woe_id=2513225"
                }
            }
        },
        "category": {
            "id": 28,
            "name": "Product Design",
            "slug": "product design",
            "position": 3,
            "parent_id": 7
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/deandavidv/the-temperfect-mug-coffee-and-tea-at-the-perfect-t"
            }
        }
    }, {
        "id": 1928575021,
        "name": "PowerUp 3.0 - Smartphone Controlled Paper Airplane",
        "blurb": "PowerUp 3.0 turns your self-made paper airplane into a smartphone-controlled flying machine",
        "goal": 50000.0,
        "pledged": 844727.9,
        "state": "live",
        "slug": "powerup-30-smartphone-controlled-paper-airplane",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1390661998,
        "state_changed_at": 1385477998,
        "created_at": 1362404201,
        "launched_at": 1385477998,
        "backers_count": 15386,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/479213/photo-full.jpg?1384296525",
            "ed": "https://s3.amazonaws.com/ksr/projects/479213/photo-ed.jpg?1384296525",
            "med": "https://s3.amazonaws.com/ksr/projects/479213/photo-med.jpg?1384296525",
            "little": "https://s3.amazonaws.com/ksr/projects/479213/photo-little.jpg?1384296525",
            "small": "https://s3.amazonaws.com/ksr/projects/479213/photo-small.jpg?1384296525",
            "thumb": "https://s3.amazonaws.com/ksr/projects/479213/photo-thumb.jpg?1384296525"
        },
        "creator": {
            "id": 393053146,
            "name": "Shai Goitein",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/416909/Shai_Profile.thumb.jpg?1384177140",
                "small": "https://s3.amazonaws.com/ksr/avatars/416909/Shai_Profile.small.jpg?1384177140",
                "medium": "https://s3.amazonaws.com/ksr/avatars/416909/Shai_Profile.medium.jpg?1384177140"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/393053146"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/393053146?signature=1388604470.ca28e47108486d5b50b1f5c6407f18aed9b5ed61"
                }
            }
        },
        "location": {
            "id": 2459115,
            "name": "New York",
            "slug": "new-york-ny",
            "short_name": "New York, NY",
            "displayable_name": "New York, NY",
            "urls": {
                "web": {
                    "discover": "https://www.kickstarter.com/discover/places/new-york-ny",
                    "location": "https://www.kickstarter.com/locations/new-york-ny"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590624.48306ff467453b75cb8cb85c4d430504ca52d33f&woe_id=2459115"
                }
            }
        },
        "category": {
            "id": 28,
            "name": "Product Design",
            "slug": "product design",
            "position": 3,
            "parent_id": 7
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/393053146/powerup-30-smartphone-controlled-paper-airplane"
            }
        }
    }, {
        "id": 318629816,
        "name": "FOLDIO - The 1st foldable studio for Smartphone",
        "blurb": "Foldio allows anybody with a smartphone to easily take high quality pictures. The new level of possibilities in Smartphone photography!",
        "goal": 10000.0,
        "pledged": 158797.55,
        "state": "live",
        "slug": "foldio-the-1st-foldable-studio-for-smartphone",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1388678733,
        "state_changed_at": 1384790733,
        "created_at": 1382370409,
        "launched_at": 1384790733,
        "backers_count": 3568,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/727992/photo-full.jpg?1387651693",
            "ed": "https://s3.amazonaws.com/ksr/projects/727992/photo-ed.jpg?1387651693",
            "med": "https://s3.amazonaws.com/ksr/projects/727992/photo-med.jpg?1387651693",
            "little": "https://s3.amazonaws.com/ksr/projects/727992/photo-little.jpg?1387651693",
            "small": "https://s3.amazonaws.com/ksr/projects/727992/photo-small.jpg?1387651693",
            "thumb": "https://s3.amazonaws.com/ksr/projects/727992/photo-thumb.jpg?1387651693"
        },
        "creator": {
            "id": 502701513,
            "name": "orange monkie",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/7731607/omg.thumb.jpg?1383911331",
                "small": "https://s3.amazonaws.com/ksr/avatars/7731607/omg.small.jpg?1383911331",
                "medium": "https://s3.amazonaws.com/ksr/avatars/7731607/omg.medium.jpg?1383911331"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/502701513"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/502701513?signature=1388604470.cdac6de8dd85e611ce148545e9fbbddef27842f5"
                }
            }
        },
        "location": {
            "id": 2442047,
            "name": "Los Angeles",
            "slug": "los-angeles-ca",
            "short_name": "Los Angeles, CA",
            "displayable_name": "Los Angeles, CA",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/los-angeles-ca",
                    "location": "http://www.kickstarter.com/locations/los-angeles-ca"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590623.51fc64d24c3772d0bc9adf4f1f0165786503ebc0&woe_id=2442047"
                }
            }
        },
        "category": {
            "id": 28,
            "name": "Product Design",
            "slug": "product design",
            "position": 3,
            "parent_id": 7
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/502701513/foldio-the-1st-foldable-studio-for-smartphone"
            }
        }
    }, {
        "id": 849119531,
        "name": "Fief - France 1429",
        "blurb": "Fief is a game of dynastic ambition, where players assume the roles of nobles in the 15th century Kingdom of France.",
        "goal": 20000.0,
        "pledged": 36726.0,
        "state": "live",
        "slug": "fief-france-1429",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1392145286,
        "state_changed_at": 1388257291,
        "created_at": 1378219394,
        "launched_at": 1388257286,
        "backers_count": 490,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/669808/photo-full.jpg?1387682917",
            "ed": "https://s3.amazonaws.com/ksr/projects/669808/photo-ed.jpg?1387682917",
            "med": "https://s3.amazonaws.com/ksr/projects/669808/photo-med.jpg?1387682917",
            "little": "https://s3.amazonaws.com/ksr/projects/669808/photo-little.jpg?1387682917",
            "small": "https://s3.amazonaws.com/ksr/projects/669808/photo-small.jpg?1387682917",
            "thumb": "https://s3.amazonaws.com/ksr/projects/669808/photo-thumb.jpg?1387682917"
        },
        "creator": {
            "id": 617871702,
            "name": "Uwe Eickert",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/2026167/academy_games_logo.thumb.jpg?1351469642",
                "small": "https://s3.amazonaws.com/ksr/avatars/2026167/academy_games_logo.small.jpg?1351469642",
                "medium": "https://s3.amazonaws.com/ksr/avatars/2026167/academy_games_logo.medium.jpg?1351469642"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/617871702"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/617871702?signature=1388604470.52cf66215ec263b0bb08cd3b5d4c5a70cb1c9779"
                }
            }
        },
        "location": {
            "id": 2506911,
            "name": "Toledo",
            "slug": "toledo-oh",
            "short_name": "Toledo, OH",
            "displayable_name": "Toledo, OH",
            "urls": {
                "web": {
                    "discover": "https://www.kickstarter.com/discover/places/toledo-oh",
                    "location": "https://www.kickstarter.com/locations/toledo-oh"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590625.ac54941cb381f41537358ead076d34da79a3191f&woe_id=2506911"
                }
            }
        },
        "category": {
            "id": 34,
            "name": "Tabletop Games",
            "slug": "tabletop games",
            "position": 1,
            "parent_id": 12
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/617871702/fief-france-1429"
            }
        }
    }, {
        "id": 814381934,
        "name": "StrongVolt SmartCharger - The Most Advanced Solar Charger",
        "blurb": "StrongVolt\u2019s SunTrack Technology keeps your iPhone, iPad and Android devices charging when others won\u2019t. Lightweight and easy to use.",
        "goal": 10000.0,
        "pledged": 13651.0,
        "state": "live",
        "slug": "strongvolt-smartcharger-the-most-advanced-solar-ch",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1392124140,
        "state_changed_at": 1388408943,
        "created_at": 1381241575,
        "launched_at": 1388408940,
        "backers_count": 183,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/710530/photo-full.jpg?1383777553",
            "ed": "https://s3.amazonaws.com/ksr/projects/710530/photo-ed.jpg?1383777553",
            "med": "https://s3.amazonaws.com/ksr/projects/710530/photo-med.jpg?1383777553",
            "little": "https://s3.amazonaws.com/ksr/projects/710530/photo-little.jpg?1383777553",
            "small": "https://s3.amazonaws.com/ksr/projects/710530/photo-small.jpg?1383777553",
            "thumb": "https://s3.amazonaws.com/ksr/projects/710530/photo-thumb.jpg?1383777553"
        },
        "creator": {
            "id": 1349306815,
            "name": "Ian Sells",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/2541626/fb_profile_picture.thumb.jpg?1336927632",
                "small": "https://s3.amazonaws.com/ksr/avatars/2541626/fb_profile_picture.small.jpg?1336927632",
                "medium": "https://s3.amazonaws.com/ksr/avatars/2541626/fb_profile_picture.medium.jpg?1336927632"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/1349306815"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/1349306815?signature=1388604470.8e77d24b3a7eca6e4debdaa75c5b40b9d7428e7b"
                }
            }
        },
        "location": {
            "id": 2487889,
            "name": "San Diego",
            "slug": "san-diego-ca",
            "short_name": "San Diego, CA",
            "displayable_name": "San Diego, CA",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/san-diego-ca",
                    "location": "http://www.kickstarter.com/locations/san-diego-ca"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590624.c549be7f60f8154fe92565483c19c1698bb3bd7b&woe_id=2487889"
                }
            }
        },
        "category": {
            "id": 52,
            "name": "Hardware",
            "slug": "hardware",
            "position": 1,
            "parent_id": 16
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/1349306815/strongvolt-smartcharger-the-most-advanced-solar-ch"
            }
        }
    }, {
        "id": 1914545924,
        "name": "Doublesix Dice: Roll Better",
        "blurb": "Cubes don't roll so well. This 12-sided die is numbered 1-6 twice.  It is rounder, and balanced. It's the iconic d6 evolved -> d(2x6).",
        "goal": 3246.0,
        "pledged": 66993.95,
        "state": "live",
        "slug": "doublesix-dice-roll-better",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1389416340,
        "state_changed_at": 1385065178,
        "created_at": 1361160743,
        "launched_at": 1385065178,
        "backers_count": 4195,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/465598/photo-full.jpg?1369506688",
            "ed": "https://s3.amazonaws.com/ksr/projects/465598/photo-ed.jpg?1369506688",
            "med": "https://s3.amazonaws.com/ksr/projects/465598/photo-med.jpg?1369506688",
            "little": "https://s3.amazonaws.com/ksr/projects/465598/photo-little.jpg?1369506688",
            "small": "https://s3.amazonaws.com/ksr/projects/465598/photo-small.jpg?1369506688",
            "thumb": "https://s3.amazonaws.com/ksr/projects/465598/photo-thumb.jpg?1369506688"
        },
        "creator": {
            "id": 916188323,
            "name": "Matt Fleming",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/221958/Matt.thumb.jpg?1370656946",
                "small": "https://s3.amazonaws.com/ksr/avatars/221958/Matt.small.jpg?1370656946",
                "medium": "https://s3.amazonaws.com/ksr/avatars/221958/Matt.medium.jpg?1370656946"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/916188323"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/916188323?signature=1388604470.a28d0d4720d386c173854a2330d314d3c2a6fa94"
                }
            }
        },
        "location": {
            "id": 2514815,
            "name": "Washington",
            "slug": "washington-dc",
            "short_name": "Washington, DC",
            "displayable_name": "Washington, DC",
            "urls": {
                "web": {
                    "discover": "https://www.kickstarter.com/discover/places/washington-dc",
                    "location": "https://www.kickstarter.com/locations/washington-dc"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590625.5bea7dd05c13e4b9267cc43a68d580a539fa7469&woe_id=2514815"
                }
            }
        },
        "category": {
            "id": 34,
            "name": "Tabletop Games",
            "slug": "tabletop games",
            "position": 1,
            "parent_id": 12
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/916188323/doublesix-dice-roll-better"
            }
        }
    }, {
        "id": 1925537625,
        "name": "Drawing Beautiful Women: The Frank Cho Method",
        "blurb": "Frank Cho, the acclaimed creator of \"Liberty Meadows,\" shares his secrets to drawing the lovely women he is renowned for.",
        "goal": 30000.0,
        "pledged": 128502.6,
        "state": "live",
        "slug": "drawing-beautiful-women-the-frank-cho-method",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1388804400,
        "state_changed_at": 1385743017,
        "created_at": 1384915728,
        "launched_at": 1385743017,
        "backers_count": 2184,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/767395/photo-full.jpg?1385589886",
            "ed": "https://s3.amazonaws.com/ksr/projects/767395/photo-ed.jpg?1385589886",
            "med": "https://s3.amazonaws.com/ksr/projects/767395/photo-med.jpg?1385589886",
            "little": "https://s3.amazonaws.com/ksr/projects/767395/photo-little.jpg?1385589886",
            "small": "https://s3.amazonaws.com/ksr/projects/767395/photo-small.jpg?1385589886",
            "thumb": "https://s3.amazonaws.com/ksr/projects/767395/photo-thumb.jpg?1385589886"
        },
        "creator": {
            "id": 1226561929,
            "name": "Frank Cho and Flesk Publications",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/8786584/Cho_Bio_Photo.thumb.jpg?1385742881",
                "small": "https://s3.amazonaws.com/ksr/avatars/8786584/Cho_Bio_Photo.small.jpg?1385742881",
                "medium": "https://s3.amazonaws.com/ksr/avatars/8786584/Cho_Bio_Photo.medium.jpg?1385742881"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/1226561929"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/1226561929?signature=1388604470.dfcebe928947928b35eed1ff6ecc5f3c4895c8aa"
                }
            }
        },
        "location": {
            "id": 2488042,
            "name": "San Jose",
            "slug": "san-jose-ca",
            "short_name": "San Jose, CA",
            "displayable_name": "San Jose, CA",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/san-jose-ca",
                    "location": "http://www.kickstarter.com/locations/san-jose-ca"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590625.8ee7f69fa0604c71eb51bd72e347dd1b314ffef1&woe_id=2488042"
                }
            }
        },
        "category": {
            "id": 3,
            "name": "Comics",
            "slug": "comics",
            "position": 2
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/1226561929/drawing-beautiful-women-the-frank-cho-method"
            }
        }
    }, {
        "id": 823158219,
        "name": "Fluent Forever: Foreign Language Pronunciation Trainers",
        "blurb": "A software package that will train your ears to hear the pronunciation of a new language in two weeks.",
        "goal": 10000.0,
        "pledged": 72158.0,
        "state": "live",
        "slug": "fluent-forever-foreign-language-pronunciation-trai",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1388704349,
        "state_changed_at": 1386112349,
        "created_at": 1383965875,
        "launched_at": 1386112349,
        "backers_count": 1415,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/752694/photo-full.jpg?1385831420",
            "ed": "https://s3.amazonaws.com/ksr/projects/752694/photo-ed.jpg?1385831420",
            "med": "https://s3.amazonaws.com/ksr/projects/752694/photo-med.jpg?1385831420",
            "little": "https://s3.amazonaws.com/ksr/projects/752694/photo-little.jpg?1385831420",
            "small": "https://s3.amazonaws.com/ksr/projects/752694/photo-small.jpg?1385831420",
            "thumb": "https://s3.amazonaws.com/ksr/projects/752694/photo-thumb.jpg?1385831420"
        },
        "creator": {
            "id": 1410039381,
            "name": "Gabriel Wyner",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/5166012/fb_profile_picture.thumb.jpg?1357993160",
                "small": "https://s3.amazonaws.com/ksr/avatars/5166012/fb_profile_picture.small.jpg?1357993160",
                "medium": "https://s3.amazonaws.com/ksr/avatars/5166012/fb_profile_picture.medium.jpg?1357993160"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/1410039381"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/1410039381?signature=1388604470.14698db81075efb5b3776e61337bfa64afe80531"
                }
            }
        },
        "location": {
            "id": 2442047,
            "name": "Los Angeles",
            "slug": "los-angeles-ca",
            "short_name": "Los Angeles, CA",
            "displayable_name": "Los Angeles, CA",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/los-angeles-ca",
                    "location": "http://www.kickstarter.com/locations/los-angeles-ca"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590623.51fc64d24c3772d0bc9adf4f1f0165786503ebc0&woe_id=2442047"
                }
            }
        },
        "category": {
            "id": 51,
            "name": "Open Software",
            "slug": "open software",
            "position": 2,
            "parent_id": 16
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/1410039381/fluent-forever-foreign-language-pronunciation-trai"
            }
        }
    }, {
        "id": 164922687,
        "name": "Declan Squared - Microfiber pocket squares & handkerchiefs",
        "blurb": "Pocket squares and handkerchiefs engineered for cleaning touch screens, eyewear, and cameras.",
        "goal": 6000.0,
        "pledged": 40266.5,
        "state": "live",
        "slug": "declan-squared-microfiber-pocket-squares-and-handk",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1389924000,
        "state_changed_at": 1386675462,
        "created_at": 1378317146,
        "launched_at": 1386675460,
        "backers_count": 1220,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/671119/photo-full.jpg?1386837971",
            "ed": "https://s3.amazonaws.com/ksr/projects/671119/photo-ed.jpg?1386837971",
            "med": "https://s3.amazonaws.com/ksr/projects/671119/photo-med.jpg?1386837971",
            "little": "https://s3.amazonaws.com/ksr/projects/671119/photo-little.jpg?1386837971",
            "small": "https://s3.amazonaws.com/ksr/projects/671119/photo-small.jpg?1386837971",
            "thumb": "https://s3.amazonaws.com/ksr/projects/671119/photo-thumb.jpg?1386837971"
        },
        "creator": {
            "id": 1340117006,
            "name": "Jason Fullmer",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/2675229/mary%20me.thumb.jpg?1349729837",
                "small": "https://s3.amazonaws.com/ksr/avatars/2675229/mary%20me.small.jpg?1349729837",
                "medium": "https://s3.amazonaws.com/ksr/avatars/2675229/mary%20me.medium.jpg?1349729837"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/1340117006"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/1340117006?signature=1388604470.60ca81c1bddfe42786813f19020de904ab288493"
                }
            }
        },
        "location": {
            "id": 2487610,
            "name": "Salt Lake City",
            "slug": "salt-lake-city-ut",
            "short_name": "Salt Lake City, UT",
            "displayable_name": "Salt Lake City, UT",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/salt-lake-city-ut",
                    "location": "http://www.kickstarter.com/locations/salt-lake-city-ut"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590624.7d0f78be60e8d2cbd1ee09380e586b736ff971ac&woe_id=2487610"
                }
            }
        },
        "category": {
            "id": 9,
            "name": "Fashion",
            "slug": "fashion",
            "position": 5
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/1340117006/declan-squared-microfiber-pocket-squares-and-handk"
            }
        }
    }, {
        "id": 875171299,
        "name": "Bicycle Pyromaniac Playing Cards",
        "blurb": "The Bicycle Pyromaniac Playing Card Deck is, one of the coolest (or should I say hottest) designs so far!",
        "goal": 6000.0,
        "pledged": 6104.0,
        "state": "live",
        "slug": "bicycle-pyromaniac-playing-cards",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1390842570,
        "state_changed_at": 1388250571,
        "created_at": 1369535887,
        "launched_at": 1388250570,
        "backers_count": 294,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/569233/photo-full.jpg?1388349576",
            "ed": "https://s3.amazonaws.com/ksr/projects/569233/photo-ed.jpg?1388349576",
            "med": "https://s3.amazonaws.com/ksr/projects/569233/photo-med.jpg?1388349576",
            "little": "https://s3.amazonaws.com/ksr/projects/569233/photo-little.jpg?1388349576",
            "small": "https://s3.amazonaws.com/ksr/projects/569233/photo-small.jpg?1388349576",
            "thumb": "https://s3.amazonaws.com/ksr/projects/569233/photo-thumb.jpg?1388349576"
        },
        "creator": {
            "id": 2104052526,
            "name": "CollectablePlayingCards.com",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/5965333/CollectablePlD30aR04aP01ZL-Hayes4a_mdm.thumb.jpg?1371873970",
                "small": "https://s3.amazonaws.com/ksr/avatars/5965333/CollectablePlD30aR04aP01ZL-Hayes4a_mdm.small.jpg?1371873970",
                "medium": "https://s3.amazonaws.com/ksr/avatars/5965333/CollectablePlD30aR04aP01ZL-Hayes4a_mdm.medium.jpg?1371873970"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/2104052526"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/2104052526?signature=1388604470.e885b3c763357d302b5bd0af96b7bae9bbf5c107"
                }
            }
        },
        "location": {
            "id": 2425938,
            "name": "Huntley",
            "slug": "huntley-il",
            "short_name": "Huntley, IL",
            "displayable_name": "Huntley, IL",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/huntley-il",
                    "location": "http://www.kickstarter.com/locations/huntley-il"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590625.21ec10ae61b7cca4b193fbacca16311e7a043fc7&woe_id=2425938"
                }
            }
        },
        "category": {
            "id": 7,
            "name": "Design",
            "slug": "design",
            "position": 4
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/2104052526/bicycle-pyromaniac-playing-cards"
            }
        }
    }, {
        "id": 2142208650,
        "name": "Silic : A shirt that cleans itself.",
        "blurb": "Self Cleaning Clothing With Hydrophobic Nanotechnology. Ultra Soft, Breathable Fabric That Stops Stains From Sweat And Drink",
        "goal": 20000.0,
        "pledged": 163090.92,
        "state": "live",
        "slug": "a-shirt-that-cleans-itself",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1390780351,
        "state_changed_at": 1386028351,
        "created_at": 1381597395,
        "launched_at": 1386028351,
        "backers_count": 2364,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/716039/photo-full.jpg?1386269756",
            "ed": "https://s3.amazonaws.com/ksr/projects/716039/photo-ed.jpg?1386269756",
            "med": "https://s3.amazonaws.com/ksr/projects/716039/photo-med.jpg?1386269756",
            "little": "https://s3.amazonaws.com/ksr/projects/716039/photo-little.jpg?1386269756",
            "small": "https://s3.amazonaws.com/ksr/projects/716039/photo-small.jpg?1386269756",
            "thumb": "https://s3.amazonaws.com/ksr/projects/716039/photo-thumb.jpg?1386269756"
        },
        "creator": {
            "id": 741186545,
            "name": "Aamir Patel",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/2273945/LUM_Founders.thumb.jpg?1369865552",
                "small": "https://s3.amazonaws.com/ksr/avatars/2273945/LUM_Founders.small.jpg?1369865552",
                "medium": "https://s3.amazonaws.com/ksr/avatars/2273945/LUM_Founders.medium.jpg?1369865552"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/741186545"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/741186545?signature=1388604470.ec8d67a6dfdfc6e06ee98dd65d984179e501f140"
                }
            }
        },
        "location": {
            "id": 2487956,
            "name": "San Francisco",
            "slug": "san-francisco-ca",
            "short_name": "San Francisco, CA",
            "displayable_name": "San Francisco, CA",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/san-francisco-ca",
                    "location": "http://www.kickstarter.com/locations/san-francisco-ca"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590626.e854c10ab8bcf6ab98bb8e4f5c8609e9c1e5f1e4&woe_id=2487956"
                }
            }
        },
        "category": {
            "id": 16,
            "name": "Technology",
            "slug": "technology",
            "position": 13
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/741186545/a-shirt-that-cleans-itself"
            }
        }
    }, {
        "id": 1265912756,
        "name": "Magnic Light iC - Intelligent Contactless Bicycle Dynamo",
        "blurb": "Magnic Light iC: The intelligent successor of the revolutionary Magnic Light dynamo- with micro-controlled steady light & extra energy",
        "goal": 40000.0,
        "pledged": 54739.39,
        "state": "live",
        "slug": "magnic-light-ic-intelligent-contactless-bicycle-dy",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1391209140,
        "state_changed_at": 1388164692,
        "created_at": 1373455285,
        "launched_at": 1388164690,
        "backers_count": 350,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/614101/photo-full.jpg?1384774795",
            "ed": "https://s3.amazonaws.com/ksr/projects/614101/photo-ed.jpg?1384774795",
            "med": "https://s3.amazonaws.com/ksr/projects/614101/photo-med.jpg?1384774795",
            "little": "https://s3.amazonaws.com/ksr/projects/614101/photo-little.jpg?1384774795",
            "small": "https://s3.amazonaws.com/ksr/projects/614101/photo-small.jpg?1384774795",
            "thumb": "https://s3.amazonaws.com/ksr/projects/614101/photo-thumb.jpg?1384774795"
        },
        "creator": {
            "id": 1700548115,
            "name": "Dirk Strothmann",
            "slug": "dynamodirk",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/1285660/DirkDavos.thumb.jpg?1329106069",
                "small": "https://s3.amazonaws.com/ksr/avatars/1285660/DirkDavos.small.jpg?1329106069",
                "medium": "https://s3.amazonaws.com/ksr/avatars/1285660/DirkDavos.medium.jpg?1329106069"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/dynamodirk"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/1700548115?signature=1388604470.f57771156b2f442ac32cf13e2f5c7522af284a1e"
                }
            }
        },
        "location": {
            "id": 640259,
            "name": "Borgholzhausen",
            "slug": "borgholzhausen-de",
            "short_name": "Borgholzhausen, Germany",
            "displayable_name": "Borgholzhausen, Germany",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/borgholzhausen-de",
                    "location": "http://www.kickstarter.com/locations/borgholzhausen-de"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590625.8b2fc2a91f3c56dd79feb426d58dd898261bca6c&woe_id=640259"
                }
            }
        },
        "category": {
            "id": 16,
            "name": "Technology",
            "slug": "technology",
            "position": 13
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/dynamodirk/magnic-light-ic-intelligent-contactless-bicycle-dy"
            }
        }
    }, {
        "id": 279794621,
        "name": "Mega Man\u2122 The Board Game",
        "blurb": "The Blue Bomber blasts his way into the board game world!",
        "goal": 70000.0,
        "pledged": 270156.0,
        "state": "live",
        "slug": "mega-mantm-the-board-game",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1390154315,
        "state_changed_at": 1386871118,
        "created_at": 1380066195,
        "launched_at": 1386871115,
        "backers_count": 2053,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/692815/photo-full.jpg?1388412482",
            "ed": "https://s3.amazonaws.com/ksr/projects/692815/photo-ed.jpg?1388412482",
            "med": "https://s3.amazonaws.com/ksr/projects/692815/photo-med.jpg?1388412482",
            "little": "https://s3.amazonaws.com/ksr/projects/692815/photo-little.jpg?1388412482",
            "small": "https://s3.amazonaws.com/ksr/projects/692815/photo-small.jpg?1388412482",
            "thumb": "https://s3.amazonaws.com/ksr/projects/692815/photo-thumb.jpg?1388412482"
        },
        "creator": {
            "id": 1821440755,
            "name": "Jasco Games",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/8126451/jasco-avatar.thumb.jpg?1383762863",
                "small": "https://s3.amazonaws.com/ksr/avatars/8126451/jasco-avatar.small.jpg?1383762863",
                "medium": "https://s3.amazonaws.com/ksr/avatars/8126451/jasco-avatar.medium.jpg?1383762863"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/1821440755"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/1821440755?signature=1388604470.8c23272d06ceff6c2ce421af172636c8dec703d2"
                }
            }
        },
        "location": {
            "id": 2442047,
            "name": "Los Angeles",
            "slug": "los-angeles-ca",
            "short_name": "Los Angeles, CA",
            "displayable_name": "Los Angeles, CA",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/los-angeles-ca",
                    "location": "http://www.kickstarter.com/locations/los-angeles-ca"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590623.51fc64d24c3772d0bc9adf4f1f0165786503ebc0&woe_id=2442047"
                }
            }
        },
        "category": {
            "id": 34,
            "name": "Tabletop Games",
            "slug": "tabletop games",
            "position": 1,
            "parent_id": 12
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/1821440755/mega-mantm-the-board-game"
            }
        }
    }, {
        "id": 332925122,
        "name": "All-Dock: Universal USB charger for Tablet, Smartphone, etc.",
        "blurb": "All-Dock: The fastest docking station in the world. Works with iPhone, iPad, Android, Apple, Samsung, Sony, HTC, Kindle, Nokia, Huawei",
        "goal": 40000.0,
        "pledged": 26666.0,
        "state": "live",
        "slug": "the-all-dock-incredibly-fast-and-beautifully-charg",
        "disable_communication": false,
        "country": "US",
        "currency": "USD",
        "currency_symbol": "$",
        "currency_trailing_code": true,
        "deadline": 1391166000,
        "state_changed_at": 1387632015,
        "created_at": 1385504869,
        "launched_at": 1387632012,
        "backers_count": 253,
        "photo": {
            "full": "https://s3.amazonaws.com/ksr/projects/775845/photo-full.jpg?1386089396",
            "ed": "https://s3.amazonaws.com/ksr/projects/775845/photo-ed.jpg?1386089396",
            "med": "https://s3.amazonaws.com/ksr/projects/775845/photo-med.jpg?1386089396",
            "little": "https://s3.amazonaws.com/ksr/projects/775845/photo-little.jpg?1386089396",
            "small": "https://s3.amazonaws.com/ksr/projects/775845/photo-small.jpg?1386089396",
            "thumb": "https://s3.amazonaws.com/ksr/projects/775845/photo-thumb.jpg?1386089396"
        },
        "creator": {
            "id": 939039986,
            "name": "Dittrich California Inc.",
            "avatar": {
                "thumb": "https://s3.amazonaws.com/ksr/avatars/8873321/dittrich_california_inc.thumb.jpg?1386254528",
                "small": "https://s3.amazonaws.com/ksr/avatars/8873321/dittrich_california_inc.small.jpg?1386254528",
                "medium": "https://s3.amazonaws.com/ksr/avatars/8873321/dittrich_california_inc.medium.jpg?1386254528"
            },
            "urls": {
                "web": {
                    "user": "http://www.kickstarter.com/profile/939039986"
                },
                "api": {
                    "user": "https://api.kickstarter.com/v1/users/939039986?signature=1388604470.561d43a43173e57e999ec0b4aa3159da2372a74e"
                }
            }
        },
        "location": {
            "id": 2362930,
            "name": "Berkeley",
            "slug": "berkeley-ca-us",
            "short_name": "Berkeley, CA",
            "displayable_name": "Berkeley, CA",
            "urls": {
                "web": {
                    "discover": "http://www.kickstarter.com/discover/places/berkeley-ca-us",
                    "location": "http://www.kickstarter.com/locations/berkeley-ca-us"
                },
                "api": {
                    "nearby_projects": "https://api.kickstarter.com/v1/discover?signature=1388590624.464bba165f33870d8463b763f07d7db574a5ce98&woe_id=2362930"
                }
            }
        },
        "category": {
            "id": 28,
            "name": "Product Design",
            "slug": "product design",
            "position": 3,
            "parent_id": 7
        },
        "urls": {
            "web": {
                "project": "http://www.kickstarter.com/projects/939039986/the-all-dock-incredibly-fast-and-beautifully-charg"
            }
        }
    }],
    "total_hits": 126390,
    "search_query": null
}
```