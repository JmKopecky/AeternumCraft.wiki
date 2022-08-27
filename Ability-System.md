The ability system consists of 7 ability slots, 4 for attacks, 4 for self-casts like protection and healing, and one as a movement spell. Each ability uses a set amount of mana, determined by adding up all the component's mana requirements, including any modifiers. Different components can be associated with individual elements, doing elemental damage that can be increased by elemental affinities and/or by the strength skill.

Elements:

Fire:
Explosive element focuses on dealing damage in short to mid bursts.

Earth:
Direct element, also defensive when on self, focuses on dealing damage immediately or quickly and protecting the user.

Air:
Faster element focuses on low cost and channeling the wind, results in flight, launch, and levitation.

Water:
More long term element, often taking the form of ice. Focuses on slowing and weakening a target, or doing long term damage, especially in conjunction with another element.

Space:
More exotic element, Focuses on things like teleportation and gravity manipulation, generally anything space related.

Energy:
Focuses on electricity and similar things, lightning, and raw energy. High mana costs comparatively.

Magic:
More exotic element, focuses on more special use things. 


Projectile based spells are fired as a projectile that is similar to an arrow. This projectile then proceeds to run the spell code of all components of the entire spell. This is done by having a class for each spell component, which each has a method to be run on use. This method is run by the projectile, for each component.

