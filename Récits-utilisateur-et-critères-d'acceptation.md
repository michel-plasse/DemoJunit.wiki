Un récit utilisateur (user story en anglais) = un cas d'utilisation décrit une fonctionnalité.

Forme :<br>
_En tant que_ adhérent<br>
_Je peux_ me connecter<br>
_Pour_ accéder aux services de la salle de sport
	
Pour vérifier qu'une fonctionnnalité est correctement implémentée, nous écrivons des
critères d'acceptation (acceptance test). Ici :
1. Je dois saisir le login et le mot de passe
1. Je dois valider
1. Si je suis reconnu, je suis reedirigé vers mon espace personnel (/home)
1. Si je ne suis pas reconnu :
	1. un message d'erreur me l'indique
	1. le formulaire garde le login que j'ai saisi, et le mote de passe est vide
1. Un lien "mot de passe oublié" est présent
1. Un lien "s'inscrire" est présent
1. Les éventuels espaces avant ou après mon login, ils ne sont pas pris en compte
1. Au bout de 3 erreurs, la connexion est bloquée pendant 10 mn