# Refonte décembre 2026

17 outils, menu commun, recherche, filtres, favoris/historique locaux, design responsive, impression. URL et intégrations conservées.

- Conversions : unités, puissance moyenne annuelle, validation.
- Chute BT : kVA, coefficient Al, facteur de charge zéro, reset et validation.
- Transformateurs : courant nominal sur kVA, neutre en mono, contrôle des entrées.
- ICC : recalcul depuis la source sans accumulation aux clics répétés.

Contrôles : 1000 kVA / (√3 × 420 V) ≈ 1374,64 A ; à 21 kV ≈ 27,49 A. 10 A à 400 V triphasé ≈ 6,93 kVA.

Limites : pas de certification normative ni de test navigateur complet. Données fabricants, tarifs, barèmes, règles RCP et API externes inchangés et à vérifier. Vérifier les politiques RLS Supabase et les restrictions de clés Maps. ICC : modèle scalaire approximatif, non destiné à valider seul les protections.
