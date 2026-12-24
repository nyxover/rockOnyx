# Rocksmish 🎸

Un genre de Rocksmith, mais dans le navigateur : apprends et joue en live des morceaux de **guitare** ou de **basse** à partir de tes propres sources.

👉 **Jouer en ligne : https://nyxover.github.io/rockOnyx/**

## Ce que ça fait

- **Manche défilant** façon Rocksmith : guitare 6 cordes ou basse 4 cordes, cordes colorées, notes qui arrivent sur la ligne de jeu.
- **Fichier audio** : glisse-dépose ton MP3/WAV/OGG, forme d'onde affichée, lecture synchronisée avec la tablature.
- **Lien YouTube ou SoundCloud** : colle l'URL, le lecteur officiel s'intègre et se synchronise avec le défilement.
- **Tablatures ASCII** : colle ou importe une tab texte ; tempo, valeur de colonne et décalage réglables pour la caler sur l'audio.
- **Mode LIVE** : score, combo et précision en temps réel grâce à la **détection de hauteur au micro** (branche ta guitare/basse en interface audio, ou joue devant le micro). Vitesse 40–130 %, boucle A/B pour bosser un passage, métronome, son de tab.
- **Mode Practice note par note** : le morceau se fige sur chaque note et attend que tu joues la bonne hauteur (accords inclus), un clic sur le manche cliquable ou une validation manuelle, avant d'avancer. Réécoute, écoute du passage au ralenti, puis reprise du LIVE depuis la note en cours.
- **4 riffs d'entraînement originaux** intégrés (2 guitare, 2 basse) pour jouer tout de suite, sans rien charger.

## Comment jouer

1. Ouvre la page et choisis **guitare** ou **basse**.
2. Charge une source : fichier audio, lien YouTube/SoundCloud, ou pars sur un riff intégré.
3. Colle/importe ta tablature ASCII, règle le tempo et le décalage jusqu'à ce que les notes tombent sur la musique.
4. Autorise le **micro** pour le scoring en LIVE et la validation en Practice (sans micro, la validation manuelle et le manche cliquable restent disponibles).
5. Commence en **Practice** pour apprendre note par note, puis passe en **LIVE** quand ça rentre.

## Limites honnêtes

- La détection micro reconnaît la hauteur jouée ; elle dépend de ton micro/interface, du bruit ambiant et du volume. Un câble direct (interface audio) donne de bien meilleurs résultats qu'un micro d'ambiance.
- YouTube et SoundCloud passent par leurs lecteurs officiels intégrés : la synchronisation dépend de ces lecteurs, et certains morceaux peuvent être bloqués à l'intégration par leur propriétaire.
- Les tablatures sont au format ASCII texte : pas d'import Guitar Pro (.gp5/.gpx) pour le moment, et le calage tempo/décalage reste à ajuster à l'oreille.
- Tout tourne en local dans ton navigateur : aucun fichier audio n'est envoyé sur un serveur.

## Technique

Un seul `index.html` autonome (HTML/CSS/JS, Web Audio API pour la détection de hauteur et le métronome). Aucune dépendance à installer : ouvre le fichier ou la GitHub Page et joue.

---

Fait avec ❤️ par [nyxover](https://github.com/nyxover) — si ça te plaît, un don sur [Ko-fi](https://ko-fi.com/nyxover) fait toujours plaisir ☕
