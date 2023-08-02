# English Version
This web application is based on an enhanced version of SummaRuNNer.

* A text field where the text to be summarized is pasted. Once pasted, there is a cross that allows resetting the field. The summary is generated in another read-only text field.
* It is possible to specify the sentence delimiter as a period or a newline.
* It is possible to specify the number of characters and sentences that the summary should contain, with default values provided.
* Once the summary is generated, both the original text and the summary are formatted (one sentence per line).
* The sentences constituting the summary are color-coded in both text fields, with colors corresponding to the dominant probability component (content, salience, novelty, absolute position, relative position, or a combination of these), totaling 6 colors.
* It is possible to remove a sentence from the summary, which will automatically select the next one (with the highest probability).
* The individual components contributing to the probability of a sentence being part of the summary can be displayed. They can be shown or hidden at will.
* Users have the option to select the components that constitute the sentence probability, and sentences are chosen in descending order of their probabilities.

When referring to the probability of a sentence, it is the probability that it becomes part of the summary.

# Version Française
Cette application web se base sur une version améliorée de SummaRuNNer.

* Un champ texte où on colle le texte a résumé. Une fois collé, il y a une croix qui permet de réinitialiser le champ. Le résumé est généré dans un autre champ texte en lecture seule.
* Il est possible de spécifier comme séparateur de phrase le point ou un retour à la ligne.
* Il est possible de spécifier le nombre de caractères et de phrase que doit contenir le résumé, des valeurs par défaut sont proposées.
* Une fois le résumé générer, le texte et le résumé sont mise en forme (une phrase par ligne).
* Les phrases constituant le résumé sont colorées dans les deux champs textes, une couleur en fonction de la composante de la probabilité qui domine (content, salience, novelty, position absolue, position relative ou plusieurs en même temps), pour un total de 6 couleurs.
* Il est possible de supprimer une phrase du résumé, ce qui va automatiquement sélectionner la suivante (avec la probabilité la plus élevée).
* Il est possible d'afficher les différentes composantes qui constitue la probabilité que la phrase fasse partie du résumé. Il est possible d'afficher et de cacher ceux que l'on veut.
* Il est possible de choisir les composantes qui constituent la probabilité de la phrase, les phrases sont choisies par ordre décroissant de leurs probabilités.

La probabilité d'une phrase est la probabilité pour qu'elle fasse partie du résumé.

# Prototypes

![Prototypes](https://github.com/Baragouine/extrasum/blob/d6a8a3e76d65a8fa9a0075d1c61cacf172687ef1/docs/specifications/prototypes.PNG)