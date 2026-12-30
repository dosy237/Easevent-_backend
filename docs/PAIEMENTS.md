# Paiements

Stripe est le seul moyen de paiement pour l'Europe. Aucune donnée bancaire ne passe par
les serveurs d'Easevent : le paiement se fait sur la page Stripe Checkout.

## Ce qui est payé

| Paiement | Bénéficiaire | Commission Easevent | Code |
| --- | --- | --- | --- |
| Billet | Organisateur | oui | `tickets/stripe_service.py` |
| Billet offert à un proche | Organisateur | oui | `tickets/gifts.py` |
| Participation au panier commun | Organisateur | non | `baskets/payments.py` |
| Abonnement Standard ou Pro | Easevent | — | `subscriptions/services.py` |

## Versement aux organisateurs

Chaque organisateur ouvre un compte Stripe Connect (type Express) depuis l'application :

1. `POST /api/payments/connect/onboard/` renvoie le lien du formulaire Stripe.
2. Stripe vérifie l'identité et l'IBAN.
3. Le webhook `account.updated` met à jour le compte dans Easevent.

Tant que ce compte n'est pas actif, le paiement d'un billet est refusé (code `organizer_not_ready`).

À chaque billet, l'argent va sur le compte de l'organisateur et la commission est retenue
au passage (`application_fee_amount`).

## Commission

Aujourd'hui : `PLATFORM_FEE_PERCENT`, 3 % pour tous. Cible : un taux par plan, voir [PLANS.md](PLANS.md).

## Webhook

Adresse : `https://<domaine>/api/stripe/webhook/`

Événements à activer dans Stripe, y compris ceux des comptes connectés :

- `checkout.session.completed`
- `checkout.session.async_payment_succeeded`
- `checkout.session.async_payment_failed`
- `checkout.session.expired`
- `account.updated`
- `charge.refunded`
- `customer.subscription.created`
- `customer.subscription.updated`
- `customer.subscription.deleted`
- `invoice.payment_failed`

La signature de chaque appel est vérifiée avec `STRIPE_WEBHOOK_SECRET`. Un appel non signé
est rejeté. En cas d'erreur de traitement, le serveur répond 500 et Stripe renvoie l'événement.

## Remboursements

| Cas | Effet |
| --- | --- |
| L'organisateur annule l'événement | Tous les billets payés sont remboursés |
| L'organisateur retire une invitation payée | Le billet est remboursé |
| Le participant demande un remboursement | Non prévu aujourd'hui |

Un remboursement reprend le versement à l'organisateur et rend la commission. Le
participant récupère la totalité.

## Abonnements

- Les produits et les prix sont créés dans Stripe au premier achat si les variables
  `STRIPE_PRICE_*` sont vides.
- Le portail client de Stripe gère la carte, les factures et la résiliation. Il faut
  l'activer une fois dans Stripe (Paramètres, Billing, Portail client).

## Tester en local

1. Mettre une clé de test `sk_test_...` dans `STRIPE_SECRET_KEY`.
2. Installer l'outil en ligne de commande de Stripe, puis :

   ```bash
   stripe listen --forward-to localhost:8003/api/stripe/webhook/
   ```

3. Copier le secret `whsec_...` affiché dans `STRIPE_WEBHOOK_SECRET` et relancer `web`.
4. Payer avec la carte de test `4242 4242 4242 4242`.

## Mobile Money

Le code gère Orange Money et MTN MoMo par Notch Pay (`tickets/mobile_money.py`). Sans clé
Notch Pay, le choix n'apparaît pas dans l'application. C'est l'état voulu pour l'Europe :
ne pas renseigner `NOTCHPAY_PUBLIC_KEY`.

## Reste à faire

Voir la section Paiements de [TODO.md](../TODO.md).
