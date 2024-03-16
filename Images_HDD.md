/**
 * This script generates a Markdown table of contents for a GitHub wiki page.
 * The end result is a block like this:
 * 
 *     ## Contents
 *     * [Header](#header)
 *       * [Subheader](#subheader)
 *         * [Sub-subheader](#sub-subheader)
 *         * [Sub-subheader 2](#sub-subheader-2)
 *     * [Header 2](#header-2)
 * 
 */

// find article headers
var headers = $('#wiki-body, .preview-content').find('h1, h2, h3, h4, h5');
var isPreview = !!$('.preview-content').length;

// find top header level (e.g., 2 if there are <h2> but no <h1> headers)
var minLevel = Math.min.apply(Math, headers.map(function() { return this.tagName.match(/\d/)[0]; }));

// build table of contents
var toc = '## Contents\n';
headers.map(function() {
	var header = $(this);
	var text = $.trim(header.text());
	var anchor = header.find('a:first').attr('id');
	if(isPreview)
		anchor = anchor.replace(/^user-content-/, '');
	var level = this.tagName.match(/\d/)[0] - minLevel + 1;

    for(var i = 1; i < level; i++)
       toc += '  ';
    toc += '* [' + text + '](#' + anchor + ')\n';
});

console.log(toc);

# TODO
- [ ] Vérifier dans le temps pour la taille du disque
- [ ] Refaire Benchmark qcow2 VS raw (snapshots intéressants)

<br>

# Etude
## Contrôles d'intégrité de l'image HDD
- [x] Stop : ok
- [x] Reboot : ok
- [x] Arrêt brutal
- [x] Désinstallation d'application
- [x] Lancement après copie de l'image >> Erreur
- [x] Lancement durant la copie de l'image, puis lancement après >> Erreur, impossible de relancer l'image.

{nbsp}

## Compression
Le gain de compression est ~80Mo soit dans les 10% entre le plus rapide et le plus performant, que ça soit entre winrar4 et winzip.

safe:
:WARNING: test
:safe


> [!NOTE]
> La compression permet de lever tout l'espace vide; c'est suffisant.
