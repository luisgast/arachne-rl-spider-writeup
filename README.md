# Arachne: teaching an 8-legged robot to walk

![Four stages: falling over, walking badly, refusing the stairs, climbing them](media/evolution.gif)

I've been 3D printing and building mechanical prototypes for years, and I wanted to build a
real robot, not just simulate one. But not *just another* walking robot. I wanted one that
notices an obstacle in its way and steps over or around it on its own, instead of blindly
walking into it.

So I'm building a spider with 8 legs and 24 servos, and it learns in simulation before the
real one exists. This is the story so far, mostly told through the things that went wrong.

**Where it stands (28 December 2026):** it climbs stairs, squeezes through passages and
ducks under low roofs in simulation. The real robot isn't built yet.

| | |
|---|---|
| **Robot** | 8 legs, 24 hobby servos, about 1.2 kg (computed from the CAD model) |
| **Brain** | a neural network with two layers, meant to run on a Raspberry Pi 4 (not tested there yet) |
| **Built with** | NVIDIA Isaac Lab, skrl (PPO), PyTorch, Blender |

**The story:**
[1 The plan](#1-the-plan) ·
[2 The robots that vanished](#2-the-robots-that-vanished) ·
[3 Four lazy legs](#3-four-lazy-legs) ·
[4 4,096 spiders](#4-4096-spiders) ·
[5 Learning from a teacher](#5-learning-from-a-teacher) ·
[6 Giving it eyes](#6-giving-it-eyes) ·
[7 The 88% that was really 0%](#7-the-88-that-was-really-0) ·
[8 Learning to duck](#8-learning-to-duck) ·
[9 It could only climb backwards](#9-it-could-only-climb-backwards) ·
[10 Where it stands](#10-where-it-stands) ·
[11 Towards the real robot](#11-towards-the-real-robot)

---

## 1. The plan

![Control loop: inputs, neural network, foot targets, servos](media/plan.png)

The network is trained by trial and error in simulation (reinforcement learning, PPO). Four
decisions shape everything else. Not all of them were there on day one, some came out of the
failures below.

- **It controls feet, not joints.** The network says where a foot should go, and geometry
  works out the three joint angles (inverse kinematics). That part is known math, so the
  network doesn't have to spend its training on it.
- **It only gets what the real robot could know.** Hobby servos report nothing back, so the
  network never sees true joint angles or its true speed. Only the critic does, the
  part that grades it during training and is thrown away afterwards (asymmetric actor-critic).
- **First a perfect map, then a camera.** I wanted to know whether seeing helps at all before
  choosing a sensor. The height map stays the interface, so the camera can be swapped later.
  Until then the map is the one input a real robot doesn't have yet.
- **Bad servos on purpose.** Every simulated robot gets its own weak, late, slightly crooked
  servos (domain randomization). A network that copes with 4,096 different bad robots
  has a better chance with the one I build.

**How I test:** every version walks the same obstacle courses, and its score is the average of
14 hard cases. Repeating a test moves it by one or two points, so I don't trust smaller
differences. I also split the results by walking direction, and chapter 7 shows why.

## 2. The robots that vanished

![Training video at four points in time, the last one is empty](media/january-nan.gif)

*January 2026. One training run, filmed at four points.*

The reward climbs, the robots spread out, and then they are gone. The reward had become
`NaN`, "not a number", and from then on the training learned from garbage. I never found the
exact cause. I was doing too much at once: walking, seeing and rough ground, all in one go.

![Many robots on rough terrain in an early version](media/gait-raycaster-rough.gif)

So I cut it down to one question: can it walk on a flat floor, blind?

## 3. Four lazy legs

![Robots walking on a flat floor, several with legs in the air](media/gait-flat-stable.gif)

*November 2026. It stays upright, but look at the legs sticking up.*

It kept walking on only some of its legs. I went through 28 rounds of
adjusting rewards, many of them to change that. None really worked.

Then I stopped tuning and measured the robot model itself:

![Weight on each foot before and after the new stance](media/legs.png)

Four of the legs are mounted 55 mm higher than the others. In the default pose they
**didn't touch the ground at all**. I had been trying to fix a geometry problem with
rewards.

A new stance put all eight feet on the floor.

<details>
<summary><b>More: the test that couldn't fail, and three reward bugs</b></summary>

<br>

**The test that couldn't fail.** The leg geometry also had errors, although I had
"verified" it. My test measured the result with the same formulas it was supposed to
check, so the mistake cancelled itself out. Measured against the physics engine, the
worst error in that test was 18.5 mm. After the fix it was 0.04 mm.

**A harmless-looking penalty stopped the learning.** I punished feet that weren't vertical.
But the default pose is a few degrees off vertical by design, so moving *towards* vertical
was punished too. The reward fell for 100,000 steps.

**A metric stayed at zero while things got worse.** My fix for that left one direction
completely unpunished. The number looked perfect. The video showed legs pushed to their
limit.

**A fairness score punished progress.** It compared how many seconds each leg was used.
Robots that survived longer collected bigger differences, so better robots scored worse.
Dividing by the episode length solved it.

**A plan I dropped.** In November I wrote that I would compare two ways of controlling
the legs: joint angles and foot positions. I never ran that comparison. Once the geometry
was right, foot positions worked, and I stayed with them.

</details>

## 4. 4,096 spiders

![Thousands of robots spreading out at the start of a training](media/swarm.gif)

This is how a training starts: 4,096 robots learn at the same time and share one brain.
What one of them finds out, all of them know.

It didn't start that way. With the detailed model from my design, the simulation kept
running out of memory and crashing. In January I trained with 64 to 128 robots at a time.
So I built a second body just for training. Same joints, roughly the same shape, about 2,000
times fewer triangles:

![The detailed design next to the simplified training robot](media/simple.png)

*The camera and the orange-tipped feet on the left were added later and aren't part of the count.*

That's why the spider in all these clips looks like a toy.

## 5. Learning from a teacher

I wrote a simple walking pattern by hand, without any learning. The network gets points for
copying it, and those points fade away once it can walk on its own (an imitation reward).

Naturally, it cheated (reward hacking). Four legs hovered about 3 mm above the floor, close enough
to look like walking to every reward I had.

A penalty for idle legs didn't help at first. It used an average over 1.5 seconds, too late
for the network to connect it with what it had done. Once it hit in exactly the moment a leg
was idle, the cheating stopped. **All eight legs carried the robot**, at 0.18 m/s and without
the teacher.

Then I made it harder again. The simulated servos had been far too strong and too precise,
so this is where the bad servos from the plan came in.

## 6. Giving it eyes

![The robot at a staircase and the height map it receives](media/map.png)

My first obstacle avoidance was ordinary code, and it worked in the cases I had thought
of. I threw it out because I wanted the robot to *learn* it. Now it gets a height map of
the ground around it and decides for itself.

![Left: the robot walks into a post. Right: it keeps clear](media/posts-before-after.gif)

*Two different spots on the course.*

**The problem:** the numbers slowly improved, and I noted "right reaction, just too late".
That was wrong. In the recorded walks, the robot only moved sideways when it touched the
post. It wasn't avoiding anything. **The post was pushing it aside.**

**The fix:** let it choose a detour once per step cycle, and give it a second map that
points where it is walking. Robots that never touch a post: from about 60% to **91%**.

Is it really the map? I hid it from the same trained network (an ablation):

| | with map | map hidden |
|---|---|---|
| gets up stairs (2.5–4 cm steps) | **88%** | 3% |
| never touches a post | **87%** | 40% |

## 7. The 88% that was really 0%

![Left: the robot stops in front of the stairs. Right: it climbs](media/stairs-before-after.gif)

*v12 and v14 are the 12th and 14th training of this series. I number them all.*

**The problem:** 88% success on stairs. Great number. But in every clip I made, the robot
stood in front of the stairs and did nothing. So I split the result by direction:

![Success by direction, and reward for standing and climbing](media/average.png)

Backwards, sideways and diagonally it was excellent. Straight ahead it **never** made it.
And it had a good reason: standing still earned more points than climbing.

**The fix:** a penalty for standing around when it should be walking. Straight ahead went
from 0% to 82%.

The robot did exactly what I paid it for, and the average hid it.

## 8. Learning to duck

![Left: the robot can't control its height. Right: it can](media/tunnel-before-after.gif)

*A 20 cm tunnel. The planned camera on top isn't in the picture, but it would have hit
the roof 9% of the time on the left, and never on the right.*

How do you teach a robot to duck? The network learns by trying small random movements,
separately for each foot. Ducking needs all eight legs at once. Random foot movements shifted the body by only
about 2 mm, so it never found out that ducking exists (an exploration problem).

So I gave it one extra output: "how high is my body". It loses points when the camera would
hit the roof, but nobody tells it when to duck.

<details>
<summary><b>More: things that didn't work</b></summary>

<br>

- **A sharper map.** Cleaner steps, but fewer robots got up the stairs. Dropped.
- **"A small network is enough."** True on flat ground, where I had measured it. Wrong as
  soon as there was a map.
- **Punishing the rocking 30 times harder.** On flat ground it rocked just as much, and on
  hard ground it got worse.
- **My explanation for the rocking.** It matched the rhythm of the gait, so I blamed the
  gait. Then I measured my hand-written gait at the same rhythm: it rocks about four times
  less. The network caused it.

</details>

## 9. It could only climb backwards

![Left: v31 climbs the stairs. Right: v33 stops in front of them](media/stairs-v31-v33.gif)

The best climber so far, v31, had a different weakness: its feet slid around while they
were standing. So I rebuilt the way it steps. My hand-written gait became the base again,
the network picks where each foot lands, and a standing foot stays where it is.

**The problem:** two versions later, v33 walked beautifully. But it stopped in front of
stairs, or so it seemed. Split by direction, it looked like this:

![Success by walking direction before and after the change](media/directions.png)

It climbed backwards almost perfectly and hardly ever forwards. It had learned every
direction separately, as if each were a new skill.

**The fix:** use the robot's symmetry. Four of its eight legs sit 55 mm higher than the others,
high and low taking turns. After an eighth of a turn, high legs would stand where low ones
were. After a quarter turn, everything matches again. So before the network sees anything, I
turn its view in quarter turns until the way ahead points "backwards", and turn its
answer back afterwards. It always believes it is doing the one thing it is good at.

Forwards went from 23% to **98%, without a single minute of training.**

It isn't a cure for everything. On the hardest stairs, with steps only 12 cm deep, it still
failed 9 times out of 10. That's what the next training was for.

## 10. Where it stands

![Blocks and a narrow passage](media/now.gif)

This is what it trains on:

![Ten kinds of terrain](media/terrains.png)

*Low tunnels, slotted floors, forests and side slopes came later.*

**v34 is the best version so far: 87.7 points, against 83.0 for v31.** It's the first one that
trained with the turned view, so everything it learns in one direction counts for all of them.
It gets up normal stairs and edges at least 98% of the time, whichever way it walks.

And it almost got lost. Around step 11,500 of 20,000 the reward became `NaN`, the same three
letters as in January. This time I had saved copies along the way, and the one from
step 10,000 is the version that scored 87.7.

The likely cause: a single robot blew up in the simulation, and its broken numbers spread to
all the others through the brain they share. Now a robot like that is caught, reset and
left out of the learning. I tested the safeguard by breaking a robot on purpose. **v35** is
the next training, and the first one with it.

There is no clip of v34 yet. This is v33, which already walks much calmer than v31:

![Left: v31 leans far over on a side slope. Right: v33 stays more upright](media/slope-before-after.gif)

*Walking across a 14 degree slope.*

<details>
<summary><b>More: the numbers</b></summary>

<br>

The score of every version since v23, over the same 14 hard cases:

![Score of versions 23 to 34](media/scores.png)

v33 leans less than v31, and its standing feet slide about half as often: 12% instead of 23% of
the time on flat ground.

| | v31 | v32 | v33 | v34 |
|---|---|---|---|---|
| **score** | 83.0 | 79.4 | 80.0 | **87.7** |
| up 4 cm stairs, 12 cm deep | **77%** | 0% | 3% | 32% |
| up 4 cm stairs, 15 cm deep | **93%** | 0% | 12% | 79% |
| up 4 cm stairs, 25 cm deep | **99%** | 33% | 51% | **99%** |
| blocks and beams | 91% | 73% | 93% | **97%** |
| steep slope | 70% | **91%** | 87% | **91%** |
| wide slots in the floor | 58% | **63%** | 59% | 62% |
| camera stays clear in tunnels | 64% | **99%** | 84% | 81% |

*v33 is shown as it was trained, before the turning trick. v34 is the copy from step 10,000.*

</details>

<details>
<summary><b>More: what these numbers don't show</b></summary>

<br>

- **The map is perfect.** With a simulated camera it had never trained on, v11 still avoided
  posts (84%), but got up the stairs only 38% of the time.
- **Wide slots are still dangerous.** v34 falls in 29% of those tests.
- **Most versions were trained once**, so small differences may be luck.
- **Each clip shows one robot.** The percentages come from tests with dozens to hundreds
  of robots.
- **Hiding the map** shows how much this network relies on it, not how good a network
  trained blind would be.
- **Most clips are sped up**, by up to 1.5 times.

</details>

## 11. Towards the real robot

![CAD model of the robot and a cut through the foot](media/cad.png)

*Left: the robot with its electronics (in color) and a camera that can turn. The feet
with the orange tips are the planned new ones, put on for this picture. Right: a cut through one
of them. The tip slides up by 0.8 mm and presses a switch, so the robot can feel the ground. Two
magnets push it back.*

The robot was never only a simulation model. I planned the inside early on: battery, Raspberry
Pi, three voltage converters and a holder for them all have their place in the body. The
camera and the foot switch came later. The new feet line up with all eight legs, but they
aren't part of the actual model yet.

The design is deliberately rough in places. It had to be good enough to start training:
the right size, the right joints, room for the parts. I'll work out the details while printing,
because that's where they show up anyway.

What's left:

1. Finish the training that broke off (v35), and get up the shortest steps too.
2. Train with a realistic camera image instead of the perfect map.
3. Test the network on the Raspberry Pi. It has to answer 50 times per second.
4. Measure real servos, starting with one leg. My values are from the datasheet and
   estimates so far.
5. Put the new feet on the model, print and build it, improve the parts along the way, and
   train again with the real numbers.

---

**Why is there no code here?** The code changes daily and wouldn't make much sense without
this story, so I'm sharing the story.
