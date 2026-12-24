+++
date = '2026-12-24T22:13:00+08:00'
draft = false
tags = ["thinking", "ai"]
title = 'The Hard Part Is Saying What You Want'
summary = "The AI fixed a stuck key in two minutes. The village in my mushroom farming game still doesn't feel village-ey enough, because I can't say what that means."
+++

The character in my game kept walking left after I let go of the key. I described it to the AI in one sentence. Two minutes later it was fixed, with tests.

The same day I told the AI the village in the game didn't feel village-ey enough. Then I admitted I wasn't clear yet on what that meant.

That one is still open.

[Writing code was never the hard part](/posts/the-hard-part-was-never-writing-code/). Now debugging, fixing bugs and testing are fast too. What still takes me time is the beginning, when I have to say precisely what I want.

#### How I Became a Mushroom Farmer

From time to time I get the burnout dream of running away to become a farmer, like every other software engineer. I once visited an oyster mushroom farm in West Java, and the idea stuck.

But I have literally zero farming skill. I'd be paying for every mistake with real money, and I'd have to wake up early. So this month I've been building a mushroom farming game with AI instead, to quench the thirst. You grow oyster mushrooms in a small village in West Java, sell them, and try not to go broke. You can [play it here](https://kumbung.pages.dev).

I spent about 40 minutes telling the AI what I wanted. It built a playable version in about 40 more.

It worked, but it didn't feel like a village. The AI asked what I'd see, hear and pass on a quiet morning walk to the food stall. I couldn't answer. I've visited villages and I knew the feel, but not the words.

A better model wouldn't have helped. It can't read that off my face.

#### "Make Them Better"

By day three the game had six minigames for farm jobs like harvesting, and I didn't like them. My first message amounted to "make them better". If I was the AI, I'd reply "tf you mean, make them better?"

It took about twenty minutes of back and forth before I could say what was wrong. Playing them well earned me almost nothing, so I skipped them. They also looked unfinished, and a few bad ones would put people off trying anything I add later.

The next day I hid all six and left plain buttons in their place. Then we iterated on just one, the mushroom harvest, until it was worth playing.

This is the harvest minigame I hid.

![The old harvest minigame, with plain circles standing in for mushrooms](harvest-before.png)

This is the same minigame now. The other five are still hidden.

![The new harvest minigame, with pixel art oyster mushrooms at different stages on wooden racks](harvest-after.png)

#### "Check That It Makes Sense"

The game also had to make sense economically. So I asked the AI to test play a full in-game year and check that everything makes sense.

Tf you mean, makes sense? In what way? For what kind of player? A careful one? A careless one? How careful? How careless? In which difficulty mode?

![Confused Nick Young with question marks around his face](confused-nick-young.jpg)

I hadn't said any of that, so the AI had picked its own meaning. It had only checked that a player still earned about the same as before my latest changes. What I meant was that you shouldn't get rich most of the time, and you shouldn't go broke most of the time either. Otherwise the game is too easy or too hard.

Even that isn't clear enough yet.

So we broke it down into six kinds of player. The average one does the daily chores but never plans ahead. The careful one waters whenever it's needed, and picks and sells every morning. Then we wrote down how often each should go broke within three years. On the hardest mode, that was about half the time for the average player and one in five for the careful one.

Then the AI simulated it. I didn't check how. I just trusted it.

The careful player went broke 95% of the time.

It was a bug. The AI found it while trying to hit our numbers. Where a minigame is hidden, you press a plain button to do the same job. Two of those buttons still gave you the result of someone who had played the minigame badly. The careful player was being punished for minigames nobody could play.

After the fix and some tuning, the careful player went broke 22% of the time. The average one landed at 61%, still above the half we'd agreed on.

It was the hardest mode, so I expected people to go broke. One in five is what made 95% look wrong.

#### Can't You Just Try Things?

You can, and that's exactly what I do. For this game it was the best way to figure out what I want. If I'd tried to pin down every detail first, I'd never have started.

That stops working once I want a specific feature or behavior. By then I have to say what's wrong with what I'm looking at. "Still not it" just gets me another gacha result. The dopamine still hits when the AI gets it right, though.

#### I Already Knew This

At work I'm already careful about being precise. In my game the worst case is a pretend farmer going broke, so I set my own standard lower. I even trusted a simulation I didn't check.

Being precise is tiring. It takes the fun out, and my farming escape starts to feel like work.

I wrote this whole post and I'm still being vague with the game.

On the days I'm not being lazy about it, I rehearse first. I open a separate AI session and talk through what I actually want to tell the AI, until I can say it clearly. It's exactly what I do at work before I talk to another human. Two things guide the rehearsal:

- **Amazon's writing style.** [This article](https://www.theprfaq.com/articles/amazon-writing-culture) says to remove ambiguity, drop the weasel words and stop disguising assumptions as facts.
- **Simplified Technical English.** It's an aerospace standard for writing maintenance instructions that are hard to misread. Sentences are short, and each word has one meaning. There's [a skill that applies it to text written for AI agents](https://github.com/danyuchn/asd-ste100-skill). If it's good enough for fixing a plane, it's good enough for my mushrooms.

Then I take the result to the session that does the building. The AI can still misunderstand me, same as a human. So I usually ask it to rephrase what I want in its own words before it starts. If it comes back wrong, all I've lost is a minute.

Anyway, I have to go tell the AI to make the village more village-ey.
