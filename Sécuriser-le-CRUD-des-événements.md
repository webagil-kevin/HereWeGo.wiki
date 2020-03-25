# Comment sécuriser l'accès aux pages CRUD des événements:

## 1. Restreindre l'accès seulement aux organisateurs (ROLE_ORG) :

### a. Méthode 1
Toutes les pages CRUD ont une route de type  `/account/events` `/account/event/new` `/account/event/{id}`

Elles commencent toutes par `/account/event`

Dans `config/packages/security.yaml` ajouter une limitation d'accès :

```php
    access_control:
        - { path: '^/account/event', roles: ROLE_ORG }
```

### b. Méthode 2

Directement dans le Controller : https://symfony.com/doc/master/bundles/SensioFrameworkExtraBundle/annotations/security.html

Dans mon controller `src/Controller/EventController.php` : 

```php
use Sensio\Bundle\FrameworkExtraBundle\Configuration\IsGranted;

...

/**
 * @Route("/account/events", name="event_account", methods={"GET"})
 *
 * @IsGranted({"ROLE_ORG"})
 */

```

## 2. Chaque organisateur ne doit voir que ses événements : 

Dans mon controller `src/Controller/EventController.php`, trouver la méthode qui affiche la liste des événements.

Remplacer `->findAll()` par `->findBy()` et passer en paramètre la restriction sur l'utilisateur (il faut ajouter également `UserInterface $user` : 

```php
use Symfony\Component\Security\Core\User\UserInterface;

...

    /**
     * @Route("/account/events", name="event_account", methods={"GET"})
     * @param EventRepository $eventRepository
     * @param UserInterface   $user
     *
     * @return Response
     */
    public function account(EventRepository $eventRepository, UserInterface $user): Response
    {
        return $this->render('event/account/index.html.twig', [
            'events' => $eventRepository->findBy(['User' => $user], ['id' => 'DESC']),
        ]);
    }
```


## 3. Bloquer l'accès à une page CRUD d'un événement qui n'est pas le notre : 

Il faut utiliser les Voters : https://symfony.com/doc/current/security/voters.html

Un petit tutoriel simple et explicite : https://www.youtube.com/watch?v=WLzNBYDN7Ck

Créer un Voter pour les événements : 
```bash
php bin/console make:voter
```

Modifier le fichier `src/Security/Voter/EventVoter.php` comme précisé dans le tutoriel vidéo : 
```php
<?php

namespace App\Security\Voter;

use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;
use Symfony\Component\Security\Core\Authorization\Voter\Voter;
use Symfony\Component\Security\Core\Security;
use Symfony\Component\Security\Core\User\UserInterface;

class EventVoter extends Voter
{
    private $security;

    public function __construct(Security $security)
    {
        $this->security = $security;
    }

    protected function supports($attribute, $subject)
    {
        return in_array($attribute, ['CRUD'])
            && $subject instanceof \App\Entity\Event;
    }

    protected function voteOnAttribute($attribute, $event, TokenInterface $token)
    {
        $user = $token->getUser();
        // if the user is anonymous, do not grant access
        if (!$user instanceof UserInterface) {
            return false;
        }

        if (!$event->getUser()) {
            return false;
        }

        if (!$this->security->isGranted('ROLE_ORG')) {
            return false;
        }

        // ... (check conditions and return true to grant permission) ...
        switch ($attribute) {
            case 'CRUD':
                return $event->getUser()->getId() === $user->getId();
                break;
        }

        return false;
    }
}

```

Dans mon controller `src/Controller/EventController.php`, sécuriser chaque méthode du CRUD en ajoutant la ligne : 

```php
$this->denyAccessUnlessGranted('CRUD', $event);
```

Attention, elle fait appel à l'objet `$event`, il faut donc l'ajouter en paramètre de la méthode, exemple : 

```php
use App\Entity\Event;

...

    /**
     * @Route("/account/event/{id}", name="event_show", methods={"GET"})
     * @param Event $event
     *
     * @return Response
     */
    public function show(Event $event): Response
    {
        $this->denyAccessUnlessGranted('CRUD', $event);

        return $this->render('event/account/show.html.twig', [
            'event' => $event,
        ]);
    }
```

