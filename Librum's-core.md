Librum's core shares it's origins with the core of [Okular](https://github.com/KDE/okular), thus the majority of documentation for Okular should hold true for Librum's core as well.

## The big picture
Librum's core mainly consists out of two components: 
* The `Document` class 
* Generators

Generators are specific to a MIME type, thus there is (usually) one generator for one MIME type (e.g. PdfGenerator). Those generators are the "low-level" components which are using specific libraries to parse a document and are able to retrieve data from it (e.g. the page count, the author, the title, images of the pages, ...).<br>
The `Document` class abstracts all of this, it is able to find out what generator a document needs and to then create it. Using this generator, the `Document` class is able to provide the needed data about a document in a unified way.
<br><br>


## How pages are displayed
Pages can be displayed in two ways:
* As Pixmaps
* As `TextPage`s

The pixmap representation of a page is basically just getting an image of the Page. Every generator needs to have at least the ability to represent a page as a pixmap. The downside of using pixmaps is, that you can only treat the page as an image, this means that its not possible to select text, search text, ...<br><br>

Some document formats however support more functionality than just representing a page as an image.
PDF, PostScript, DVI and DeJaVu for example contains a machine readable representation of the
included text. For those document formats Librum provides additional features like text search,
text extraction and text selection.

To access the text from the documents the generators must extract it somehow and make it available
to the document class. However for the text selection feature the document class must also know <em>where</em>
the extracted text is located on the page. For a zoom factor of 100% the absolute position of
the text in the document can be used, however for larger or smaller zoom factors the position
must be recalculated. To make this calculation as easy as possible, the Generators return an
abstract representation (\ref Okular::TextPage) of the text which includes every character together
with its <em>normalized</em> position. Normalized means that the width and height of the page is
in the range of 0 to 1, so a character in the middle of the page is at x=0.5 and y=0.5.


So when you want to know where this character is located on the page which is zoomed at 300%, you just
multiply the position by 3 * page width (and page height) and get the absolute position for this zoom level.
<br><br>


## Creating your own Generator
To provide a short overview and don't re-implement an existing generator we'll work on a Generator
for the "Magic" format, a non existing, pure virtual format :)

Lets assume we have some helper class (MagicHelper) which provides the following functionality for this
document format:
 * Loading a document
 * Retrieving number of pages
 * Returning a fixed size picture representation of a page

The class API looks like this

```cpp
class MagicHelper
{
    public:
        MagicHelper();
        ~MagicHelper();

        bool loadDocument( const QString &fileName );

        int numberOfPages() const;

        QSize pageSize( int pageNumber ) const;

        QImage pictureOfPage( int pageNumber ) const;

        class TextInfo
        {
            public:
                typedef QList<TextInfo> List;

                QChar character;
                qreal xPos;
                qreal yPos;
                qreal width;
                qreal height;
        };

        TextInfo::List textOfPage( int pageNumber );

    private:
        ...
};
```

The methods should be self explaining.
Our first version of our Generator is a basic one which just provides page pictures to the document class.

The API of the Generator looks like the following:

```cpp
#include "magichelper.h"
#include "/core/generator.h"

class MagicGenerator : public Okular::Generator
{
    public:
        MagicGenerator( QObject *parent, const QVariantList &args );
        ~MagicGenerator();

        bool loadDocument( const QString &fileName, QVector<Okular::Page*> &pages );

        bool canGeneratePixmap() const;
        void generatePixmap( Okular::PixmapRequest *request );

    protected:
        bool doCloseDocument();

    private:
        MagicHelper m_magicHelper;
};
```

The implementation of the Generator looks like this:

```cpp
#include "core/page.h"
#include "magicgenerator.h"

OKULAR_EXPORT_PLUGIN(MagicGenerator, "libokularGenerator_magic.json")

MagicGenerator::MagicGenerator( QObject *parent, const QVariantList &args )
    : Okular::Generator( parent, args )
{
}

MagicGenerator::~MagicGenerator()
{
}

bool MagicGenerator::loadDocument( const QString &fileName, QVector<Okular::Page*> &pages )
{
    if ( !m_magicHelper.loadDocument( fileName ) ) {
        emit error( i18n( "Unable to load document" ), -1 );
        return false;
    }

    pagesVector.resize( m_magicHelper.numberOfPages() );

    for ( int i = 0; i < m_magicHelper.numberOfPages(); ++i ) {
      const QSize size = m_magicHelper.pageSize( i );

      Okular::Page * page = new Okular::Page( i, size.width(), size.height(), Okular::Rotation0 );
      pages[ i ] = page;
    }

    return true;
}

bool MagicGenerator::doCloseDocument()
{
    return true;
}

bool MagicGenerator::canGeneratePixmap() const
{
    return true;
}

void MagicGenerator::generatePixmap( Okular::PixmapRequest *request )
{
    QImage image = m_magicHelper.pictureOfPage( request->pageNumber() );

    image = image.scaled( request->width(), request->height(), Qt::IgnoreAspectRatio, Qt::SmoothTransformation );

    request->page()->setPixmap( request->id(), new QPixmap( QPixmap::fromImage( image ) ) );

    signalPixmapRequestDone( request );
}
```

As you can see implementing a basic Generator is quite easy.<br>
The `loadDocument()` method opens the document file and extracts the number of pages. For every page in the document it adds an `Okular::Page` object to the pages vector which is passed in as method argument. Each page is initialized with its page number, width, height and initial rotation. These page objects will be stored in the document object and act as a container for the picture representation of the pages. This code is the same for nearly every Generator. On an failure the error() signal can be emitted to inform the user about the issue. This code is the same for nearly every Generator.

In the `doCloseDocument()` method you should close the document and free all resources you have allocated in `openDocument()`.

Now we come to the picture creation methods. The `canGeneratorPixmap()` method returns whether the Generator is currently
able to handle a new pixmap generation request. For a simple Generator like our one that's always the case as it works
linear, however a multithreaded Generator might return `false` here if it is still waiting for one of its working
threads to finish. In this case the document class will try to request the pixmap later again.

The `generatePixmap()` method does the actual fetching of the picture for a page. The page number, requested width and
height of the page is encapsulated in the passed `Okular::PixmapRequest` object.
So the task of the Generator is to create a pixmap of the requested page in the requested size and then store this
pixmap in the `Okular::Page` object which is associated with the page request.
When this task is finished, the Generator has to call `signalPixmapRequestDone()` with the page request object
as argument. This extra call is needed to allow the Generator to use signals and slots internally and create the
pixmap asynchronously.

So now you have the code of a working Okular Generator, the next step is to tell Librum about the new plugin.
Like in other places in KDE that is done by .desktop files, which are installed to the services directory.

Every Generator needs 1 .json, 3 .desktop files, and 1 .xml file:
* libokularGenerator_&lt;name&gt;.json
* okularApplication_&lt;name&gt;.desktop
* okular&lt;name&gt;.desktop
* org.kde.mobile.okular_&lt;name&gt;.desktop
* org.kde.okular-&lt;name&gt;.metainfo.xml

where &lt;name&gt; should be the name of the document format. So for our Magic Generator we
create the following 4 files:

* libokularGenerator_magic.json
* okularApplication_magic.desktop
* okularMagic.desktop
* org.kde.mobile.okular_magic.desktop
* org.kde.okular-magic.metainfo.xml

where libokularGenerator_magic.json has the following content something like this

```json
{
    "KPlugin": {
        "Authors": [
            {
                "Email": "author@hosting.suffix",
                "Name": "Proud Author",
            }
        ],
        "Copyright": "© 2042 Proud Author",
        "Id": "okular_magic",
        "License": "GPL",
        "MimeTypes": [
            "text/magic",
            "text/x-magic"
        ],
        "Name": "Magic Backend",
        "Version": "0.1.0"
    },
    "X-KDE-Priority": 1,
    "X-KDE-okularAPIVersion": 1,
    "X-KDE-okularHasInternalSettings": true
}
```

The last five fields has the special meaning to Librum

* <b>MimeType</b> The mimetype or list of mimetypes of the supported document format(s)
* <b>X-KDE-Priority</b> When multiple Generators for the same mimetype exists, the one with the highest priority is used
* <b>X-KDE-okularAPIVersion</b> The version of the Generator Plugin API ('1' currently)
* <b>X-KDE-okularHasInternalSettings</b> Is 'true' when the Generator provides configuration dialogs

The first .desktop file has the following content:

```
[Desktop Entry]
MimeType=application/x-magic;
Terminal=false
Name=okular
GenericName=Document Viewer
Exec=okular %U
Icon=okular
Type=Application
InitialPreference=7
Categories=Qt;KDE;Graphics;Viewer;
NoDisplay=true
X-KDE-Keywords=Magic
```

You can use the file as it is, you just have to adapt the mimetype. This file is needed to allow Librum
to handle multiple mimetypes.

The second .desktop file looks like this:

```
[Desktop Entry]
Icon=okular
Name=okular
X-KDE-ServiceTypes=KParts/ReadOnlyPart
X-KDE-Library=okularpart
Type=Service
MimeType=application/x-magic;
```

where

* <b>X-KDE-Library</b> The name of the plugin library

You can use the file as it is as well, you just have to adapt the mimetype. This file is needed to allow
the Okular part to handle multiple mimetypes.

The third .desktop file contains data for the mobile version

```
[Desktop Entry]
MimeType=application/x-magic;
Name=Reader
GenericName=Document viewer
Comment=Viewer for various types of documents
TryExec=kpackagelauncherqml -a org.kde.mobile.okular
Exec=kpackagelauncherqml -a org.kde.mobile.okular %u
Terminal=false
Icon=okular
Type=Application
Categories=Qt;KDE;Graphics;Office;Viewer;
InitialPreference=2
NoDisplay=true
X-KDE-Keywords=Magic
```

And the last .xml file has the following content

```
<?xml version="1.0" encoding="utf-8"?>
<component type="addon">
  <id>org.kde.okular-md</id>
  <extends>org.kde.okular.desktop</extends>
  <metadata_license>CC0-1.0</metadata_license>
  <project_license>GPL-2.0+ and GFDL-1.3</project_license>
  <name>Magic</name>
  <summary>Adds support for reading Magic documents</summary>
  <mimetypes>
    <mimetype>application/magic</mimetype>
  </mimetypes>
  <url type="homepage">https://okular.kde.org</url>
</component>
```

The last piece you need for a complete Generator is a CMakeLists.txt which compiles and installs the
Generator. Our CMakeLists.txt looks like the following:

```cmake
add_definitions(-DTRANSLATION_DOMAIN="okular_magic")

macro_optional_find_package(Okular)

include_directories( ${OKULAR_INCLUDE_DIR} ${KF5_INCLUDE_DIR} ${QT_INCLUDES} )

########### next target ###############

set( okularGenerator_magic_PART_SRCS generator_magic.cpp )

target_link_libraries( okularGenerator_magic PRIVATE okularcore KF5::I18n KF5::KIOCore )

install( TARGETS okularGenerator_magic DESTINATION ${PLUGIN_INSTALL_DIR} )

########### install files ###############

install( FILES okularMagic.desktop  DESTINATION  ${KDE_INSTALL_KSERVICES5DIR} )
install( PROGRAMS okularApplication_magic.desktop org.kde.mobile.okular_magic.desktop DESTINATION ${KDE_INSTALL_APPDIR} )
install( FILES org.kde.okular-magic.metainfo.xml DESTINATION ${KDE_INSTALL_METAINFODIR} )
```

The `macro_optional_find_package(Okular)` call is required to make the `${OKULAR_INCLUDE_DIR}` and `${OKULAR_LIBRARIES}`
variables available.

Now you can compile the Generator plugin and install it. After a restart of Librum the new plugin is available
and you can open Magic documents.
<br><br>


## Adding TextPage support
In this section we want to extend our Magic Generator to support text search, text extraction and selection
as well. For that the Generator must provide an `Okular::TextPage`
object for every page which contains readable text.

Since we use the helper class `MagicHelper` to read the data from the document we have to extend it first,
so the new API looks as the following:

```cpp
class MagicHelper
{
    public:
        MagicHelper();
        ~MagicHelper();

        bool loadDocument( const QString &fileName );

        int numberOfPages() const;

        QSize pageSize( int pageNumber ) const;

        QImage pictureOfPage( int pageNumber ) const;

        class TextInfo
        {
            public:
                typedef QList<TextInfo> List;

                QChar character;
                qreal xPos;
                qreal yPos;
                qreal width;
                qreal height;
        };

        TextInfo::List textOfPage( int pageNumber );

    private:
        ...
};
```
`MagicHelper` has the new internal class `TextInfo` now, which contains a character and
its absolute position on a page. Furthermore `MagicHelper` provides a method `textOfPage()`
which returns a list of all `TextInfo` objects for a page.

That's really an optimistic API, in reality it is sometimes quite hard to find out
the position of single characters in a document format.

With the extension of our helper class we can continue on extending our Generator now:

```cpp
#include "magichelper.h"

#include <okular/core/generator.h>

class MagicGenerator : public Okular::Generator
{
    public:
        MagicGenerator( QObject *parent, const QVariantList &args );
        ~MagicGenerator();

        bool loadDocument( const QString &fileName, QVector<Okular::Page*> &pages );

        bool canGeneratePixmap() const;
        void generatePixmap( Okular::PixmapRequest *request );

        virtual bool canGenerateTextPage() const;
        virtual void generateTextPage( Okular::Page *page, enum Okular::GenerationType type = Okular::Synchronous );

    protected:
        bool doCloseDocument();

    private:
        MagicHelper m_magicHelper;
};
\endcode

We have extended the `MagicGenerator` class by two methods `canGenerateTextPage()` and `generateTextPage()`.
The first method is equal to `canGeneratePixmap()`, it returns whether the Generator is currently able to
handle a new text page generation request. For linear Generators that should be always the case, however
when the generation is done in a separated worker thread, this method might return `false`.
In this case the document class will try to request the text page later again.

The second method will generate the `Okular::TextPage` object for the passed page. Depending on the capabilities
of the Generator and the passed type parameter that is done synchronously or asynchronously.

Let us take a look at the implementation of these methods in our `MagicGenerator`:

```cpp
#include <okular/core/textpage.h>

...

MagicGenerator::MagicGenerator( QObject *parent, const QVariantList &args )
    : Okular::Generator( parent, args )
{
    setFeature( TextExtraction );
}

bool MagicGenerator::canGenerateTextPage() const
{
    return true;
}

void MagicGenerator::generateTextPage( Okular::Page *page, enum Okular::GenerationType )
{
    MagicHelper::TextInfo::List characters = m_magicHelper.textOfPage( page->number() );
    if ( characters.isEmpty() )
        return;

    Okular::TextPage *textPage = new Okular::TextPage;
    for ( int i = 0; i < characters.count(); ++i ) {
        qreal left = characters[ i ].xPos / page->width();
        qreal top = characters[ i ].yPos / page->height();
        qreal right = (characters[ i ].xPos + characters[ i ].width) / page->width();
        qreal bottom = (characters[ i ].yPos + characters[ i ].height) / page->height();

        textPage->append( characters[ i ].character,
                          new Okular::NormalizedRect( left, top, right, bottom ) );
    }

    page->setTextPage( textPage );
}
```

As you can see the `generateTextPage()` method just iterates over the list of characters returned
by our `MagicHelper` helper class and adds the character and its normalized bounding rect to
the Okular::TextPage object. At the end the text page is assigned to the page. We don't pay
attention to the `GenerationType` parameter here, if your Generator want to use threads, it should
check here whether the request shall be done asynchronously or synchronously and start the generation
according to that. Additionally we have to tell the `Okular::Generator` base class that we support
text handling by setting this flag in the constructor.

In this state we can now search, select and extract text from Magic documents.