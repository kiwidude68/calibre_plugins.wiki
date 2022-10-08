[![MobileRead][mobileread-image]][mobileread-url]
[![History][changelog-image]][changelog-url] 

## Introduction

This plugin offers a download source for book metadata including some excellent quality covers by retrieving from [barnesandnoble.com](http://www.barnesandnoble.com/).

It is designed to either supplement or replace the metadata plugins that come with Calibre. You cannot get any get any tags (genres) from this plugin as Barnes & Noble do not have any such information on a book detail page.

However it does have higher quality covers available in larger sizes than many of the other metadata plugins offer, as well as series information.

## Main Features

- Can retrieve title, author, series, isbn, comments, rating, publisher, publication date and covers
- Also retrieves a Barnes & Noble id, which is really just a combination of ISBN and book information that can be used to directly jump to the page for a specific book from the book details pane (like Goodreads/ISBN etc).
- Option to customise the number of ISBN editions to consider when doing title/author searches. Set this to 1 for maximum download speed, with a risk that the first edition chosen does not have a large cover available.
- Option to retrieve all contributors to a book as an author. By default this is turned off, however B&N is able to provide illustrators, editors etc should you want these retrieved.

## Configuration

Access the configuration dialog via either of:
- Preferences -> Metadata download -> Barnes & Noble -> Configure selected source
- Edit Metadata -> Configure download metadata -> Barnes & Noble -> Configure selected source

![Configuration Dialog](https://github.com/kiwidude68/calibre_plugins/raw/main/barnes_noble/.docs/configuration.png)

The **Metadata fields to download** section is common to all metadata download plugins, and allows you to exclude fields from the plugin that you do not want to overwrite from this particular source.

| Option  |Description |
| ------| ----------- |
| Maximum title/author matches | Defaults to 1 meaning only first match if multiple will be compared.
| Get all authors | If unchecked, only the primary authors for this book are returned.

## Donations

If you enjoy my calibre plugins or extensions, please feel free to show your appreciation!

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)][donate-url]

[paypal.me/kiwicalibre][donate-url]

[donate-url]: https://www.paypalme/kiwicalibre

[mobileread-image]: https://img.shields.io/badge/MobileRead-Plugin%20Thread-blue?logo=data:image/x-icon;base64,AAABAAEAEBAAAAEAIABoBAAAFgAAACgAAAAQAAAAIAAAAAEAIAAAAAAAQAQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAns32/zqT5v8SeeD/Enng/xJ54P8SeeD/LYvl/3+78v8AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAZazv/xJ54P8SeeD/Enng/zqT5v9Jm+n/HoLi/xJ54P8SeeD/OpPm/wAAAAAAAAAAAAAAAAAAAAAAAAAAzub7/xJ54P8SeeD/Enng/4/D9P/p6en/0tLS/8Tc8P8SeeD/Enng/xJ54P+Pw/T/AAAAAAAAAAAAAAAAAAAAAL3e+v8SeeD/Enng/xJ54P+93vr/Wlpa/zc3N/8AAAAAEnng/xJ54P8SeeD/f7vy/wAAAAAAAAAAAAAAAAAAAAAAAAAAHoLi/xJ54P8SeeD/T3+r/yQkJP9+jpz/Zazv/xJ54P8SeeD/Enng/73e+v8AAAAAAAAAAAAAAAAAAAAAz8Kt/66uof+Gj4L/ho+C/5SKb/+Vh2j/ho+C/4aPgv+Gj4L/ho+C/5OVgv+6qYP/yryi/wAAAAAAAAAAp5BW/6eQVv+nkFb/p5BW/6eQVv+nkFb/p5BW/6eQVv+nkFb/p5BW/6eQVv+nkFb/p5BW/6eQVv8AAAAA6ePb46eQVv+nkFb/p5BW/6eQVv+nkFb/xLWY/8/Crf/Pwq3/vq6N/7qogv+6qIL/uqiC/7qogv+nkFb/5uDW/+bg1v+nkFb/p5BW/6eQVv+nkFb/p5BW/+zn4f///////////8zMzP92dnb/VFRU/9nZ2f//////taJ5/8/Crf/m4Nb/p5BW/6eQVv+nkFb/p5BW/6eQVv/m4Nb////////////MzMz/k5OT/8zMzP/z8/P//////8S1mP/EtZj/5uDW/6eQVv+nkFb/p5BW/6eQVv+nkFb/oZ6Z/5OTk//m5ub/////////////////8/Pz/3Z2dv9xcHD/j4h7/9rRwf+nkFb/p5BW/6eQVv+nkFb/VVNP/8zMzP/z8/P/dnZ2/9nZ2f///////////5OTk//z8/P//////3Rxa//Pwq3/p5BW/6eQVv+nkFb/p5BW/2FgYP///////////76+vv/MzMz///////////+ioqL/oqKi/76+vv91b2X/z8Kt/6eQVv+nkFb/p5BW/6eQVv+JfWX/bGtq/4WFhf+FhYX//////////////////////76+vv++vr7/taJ5/8/Crf+nkFb/p5BW/6eQVv+nkFb/p5BW/8m7ov//////+Pb1/+bg1v/g2Mz/z8Kt/8/Crf+6qIL/uqiC/6eQVv/m4Nb/uqmD/7qpg/+nkFb/p5BW/6eQVv+nkFb/rZZh/7qpg/+/r43/z8Kt/8/Crf/m4NYd5uDWVQAAAAAAAAAA8A8AAOAHAADAAwAAwEMAAOADAADAAQAAgAEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAMAAA==
[mobileread-url]: https://www.mobileread.com/forums/showthread.php?t=132508

[changelog-image]: https://img.shields.io/badge/History-CHANGELOG-blue.svg
[changelog-url]: [CHANGELOG.md](https://github.com/kiwidude68/calibre_plugins/blob/main/barnes_noble/CHANGELOG.md)
