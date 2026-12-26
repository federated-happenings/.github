<p align="center"><img src="https://raw.githubusercontent.com/federated-happenings/.github/main/profile/header.gif" alt="Five advertising columns of different sizes, each with its own posters, turning once" width="100%"></p>

<h3 align="center">What is on around you. On walls that belong to the people who live there.</h3>

<p align="center">
<a href="https://github.com/federated-happenings/happenings#start"><b>Start your own wall</b></a> &nbsp;&nbsp;
<a href="https://github.com/federated-happenings/happenings/blob/main/docs/community.md"><b>Run one for a group</b></a> &nbsp;&nbsp;
<a href="https://github.com/federated-happenings/happenings/blob/main/docs/index-node.md"><b>Connect a region</b></a>
</p>

Concerts, readings, repair cafés: every place announces them somewhere else. **Happenings** reads the websites of the places you like, hangs what is on as posters on one wall, and puts your yes into your calendar. No ads, no tracking, no platform in between.

<table>
<tr>
<td width="33%"><img src="https://raw.githubusercontent.com/federated-happenings/happenings/main/docs/images/phone-wall.png" alt="The wall: posters for the coming days"></td>
<td width="33%"><img src="https://raw.githubusercontent.com/federated-happenings/happenings/main/docs/images/phone-venue.png" alt="A venue's page in its own colours and typeface"></td>
<td width="33%"><img src="https://raw.githubusercontent.com/federated-happenings/happenings/main/docs/images/phone-agent.png" alt="A venue without a feed, read by a language model"></td>
</tr>
<tr>
<td><b>One wall.</b> The better it fits you, the larger the poster.</td>
<td><b>Their look.</b> Every place keeps its colours and its type.</td>
<td><b>Many sources.</b> Feeds, event data, or a model that reads along.</td>
</tr>
</table>

<sub>All events in the pictures are invented sample data.</sub>

## Many walls, one city

Each instance reads a few places and shares what it found, so nobody has to read everything. They meet at an index that anybody can run on a small server. Whom you follow and where you go never leaves your instance.

```mermaid
flowchart LR
    A[Yours<br>at home] <--> I[(Index<br>of a region)]
    B[A club's<br>or collective's] <--> I
    C[A neighbour's<br>with a language model] <--> I
```

## Repositories

| | |
| --- | --- |
| [**happenings**](https://github.com/federated-happenings/happenings) | The app and the index, in one program |
| [**plugins**](https://github.com/federated-happenings/plugins) | Directory of plugins the app can install |
| [**plugin-sdg**](https://github.com/federated-happenings/plugin-sdg) | The first plugin, and a template for yours: which Sustainable Development Goals is an event about? |
| [**recipes**](https://github.com/federated-happenings/recipes) | Reading instructions for single websites, still to come |

## Join in

It is early: the app runs, but it has not yet proven itself with many real venues. The most useful thing right now is to try it with the places around you and [tell us what it reads wrongly](https://github.com/federated-happenings/happenings/issues). If you write code, start with [CONTRIBUTING](https://github.com/federated-happenings/happenings/blob/main/CONTRIBUTING.md).

<sub>Auf Deutsch: Happenings sammelt, was bei euch los ist, auf einer Wand, die euch gehört. Die App spricht Deutsch, Fragen und Hinweise gern auch. &nbsp; AGPL-3.0</sub>
