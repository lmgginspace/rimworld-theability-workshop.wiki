Parachronic technology is the set of devices your colony needs to search for universes and characters, and to bring them to your world. It is a late-game technology, and it needs someone very special to work.

## Research

Everything starts with the _**Parachronics**_ research project (ultra tech, requires _Advanced fabrication_). When it is completed, a letter explains what your colony has just unlocked, and all the buildings below become available in the architect menu (_Misc_, except the pulse battery, which is in _Power_).

<!-- Screenshot: research project / discovery letter -->

## Buildings

<table>
  <tr>
    <th>Building</th>
    <th>Purpose</th>
    <th>Power</th>
  </tr>
  <tr>
    <th>Parachronic computer array</th>
    <td>Performs all the long tasks: searches, projections and atomizations. Only one can exist per map.</td>
    <td>3000 W</td>
  </tr>
  <tr>
    <th>Parachronic tracking system</th>
    <td>The interface used by your colonists to give orders to the computer array: search for universes or characters, project characters, atomize objects.</td>
    <td>350 W</td>
  </tr>
  <tr>
    <th>Projection platform</th>
    <td>The place where projected characters appear.</td>
    <td>100 W</td>
  </tr>
  <tr>
    <th>Pulse battery</th>
    <td>Stores the huge amount of energy that projections need. It cannot power other buildings.</td>
    <td>Configurable charge rate</td>
  </tr>
  <tr>
    <th>Character-pedia</th>
    <td>A catalog of characters, and the device used to store your own colonists as characters. It needs no power. See [[Characters ‐ Collecting]] and [[Characters ‐ Storing]].</td>
    <td>None</td>
  </tr>
  <tr>
    <th>Cryptoarchive</th>
    <td>Eight cryptosleep chambers to keep your collection of characters safe. See [[Characters ‐ Collecting]].</td>
    <td>None</td>
  </tr>
</table>

## Final adjustments

When built, the _**parachronic computer array**_ and the _**projection platform**_ are just an inert structure. Their inspection panel says that final adjustments are needed, and shows how much work remains.

<!-- Screenshot: inspection panel "Not working, final adjustments needed" -->

* Select a colonist who has [[The Ability]].
* Right-click the building and choose _"Adjust (building)"_.
* The colonist will work on it for a while. When the remaining work reaches 0%, the building is replaced by its working version.

Only people with "The Ability" can do it: for anyone else, the option appears disabled, explaining why.

## The parachronic computer array

The computer array runs one task at a time. Select it to see the current task, its progress and the time left.

* **Starting a task while another one is running** asks for confirmation first, because the current task and its progress would be lost.
* **Cancelling**: the _"Cancel current task"_ button stops the current task.
* **Power cuts**: if the array loses power, the task is paused until power comes back, and a part of its progress is lost (10% of the total work by default, once per power cut). This percentage can be changed in the mod settings, from 0% (nothing is lost) to 100% (everything is lost).

<!-- Screenshot: computer array with a task in progress and its progress bar -->

## Pulse batteries

Projections need much more energy than a power grid can deliver at once, so it is stored in _**pulse batteries**_.

* They charge from the power grid they are connected to, at the charge rate you choose (from 100 W to 10 kW, with the _"Reduce/Increase charge rate"_ buttons).
* A full battery stops demanding power from the grid.
* Their stored energy can only be used for parachronic tasks: they never power other buildings.
* If a battery is disconnected from any grid, its energy dissipates very quickly, generating a lot of heat.
* Each battery holds up to 5000 Wd. The inspection panel shows the stored energy, and how many kilograms of matter it could project.

Projecting a character costs 150 Wd per kilogram by default (this ratio can be changed in the mod settings), so an average person needs the energy of a few full batteries. See [[Characters ‐ Projecting]].
