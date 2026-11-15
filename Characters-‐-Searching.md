One of the main features of the mod allows you to search for characters from other universes using a Parachronic Computer Array. This is a way to bring characters to your colony through a balanced, gameplay-integrated system. If you somehow just want to materialize characters directly without all that hassle, you can always use provided development mode commands.

## Requirements

* A built and adjusted _**parachronic computer array**_.
* A built _**parachronic tracking system**_.
* Sufficient power supply.
  * If power is cut during the search, the task is paused until power comes back, and part of its progress is lost (10% of the total by default, configurable in the mod settings).
* A colonist as the operator.
  * Must be capable of intellectual.

## How to search for a character

* Select the _**parachronic tracking system**_.
* In the building’s command bar, select _"Search for character"_. You will be prompted to select a colonist to make the search request.
  * Alternatively, you can select a colonist, right-click the _**tracking system**_, and order the search through the usual float menu.
<img width="570" height="180" alt="" src="https://github.com/user-attachments/assets/bfe73319-7a3f-4f86-b543-1c693890472d" />

* Define the search criteria in the window that opens up.
<img width="510" height="300" alt="" src="https://github.com/user-attachments/assets/a0c79f27-f8d3-470c-8696-a266f9646303" />

* Click _"Start search"_ to begin.

If the _**computer array**_ is already busy with another task, you will be asked to confirm before replacing it, since the current task and its progress would be lost.

## Search progress
The search task is assigned to the _**parachronic computer array**_. Progress can be monitored by selecting it, and it is gained continuously over time, displayed as a percentage and the time left. A progress bar is also drawn on the building. The task is costly and can take several in-game days.

<img width="400" height="400" alt="" src="https://github.com/user-attachments/assets/1e0dfcb5-8220-46fc-940f-e3d76c62e922" />

## Search results

When a character is found, a notification letter appears. It shows information about the character, such as its _name_, _universe of origin_ and _archetypes_. The character, its universe, the universe traits and the archetypes become discovered. The search could also be unsuccessful, due to the criteria being too strict, or because there are no more characters to discover. A letter is shown in that case too.

<img width="240" height="55" alt="04" src="https://github.com/user-attachments/assets/b970145a-1e80-43dd-bdad-aba13605648b" />

<img width="320" height="240" alt="05" src="https://github.com/user-attachments/assets/b1c5a9ed-eca7-4752-a921-3318a38778d9" />

## Regarding search criteria

Search criteria lets you specify characteristics about the desired character, so you can find the character you want more easily. But you have to take into account that criteria are a double-edged sword. While adding these will make the search process shorter, being too strict could result in unsuccessful searches if no character matches with the criteria.

<table>
  <tr>
    <th>Criterion</th>
    <th>Effect</th>
    <th>Time factor</th>
  </tr>
  <tr>
    <th>Home universe</th>
    <td>The character must come from a given universe (only discovered universes can be chosen).</td>
    <td>x0.1</td>
  </tr>
  <tr>
    <th>Archetype</th>
    <td>The character must have a given archetype (only discovered archetypes can be chosen).</td>
    <td>x0.75</td>
  </tr>
  <tr>
    <th>Sex</th>
    <td>The character must be of a given sex.</td>
    <td>x0.75</td>
  </tr>
  <tr>
    <th>Trait</th>
    <td>The character must have a given trait.</td>
    <td>x0.75</td>
  </tr>
  <tr>
    <th>Skill</th>
    <td>The character must have a level higher than 8 in a given skill.</td>
    <td>x0.75</td>
  </tr>
</table>

The _home universe_ criterion is by far the most powerful one, so it is usually a good idea to search for universes first (see [[Universes ‐ Searching]]).

## Search time

A character search without criteria takes a bit more than 5 days. The time factors of the chosen criteria multiply that time, and so does the number of unknown characters that match them: the fewer candidates, the longer the search (up to x1.5 when only one is left), and the more candidates, the shorter (down to x0.5 with eight or more).

The time shown in the search window is exact: it is the same one the _**computer array**_ shows when the search starts. The global character search time multiplier in the mod settings also affects it.
