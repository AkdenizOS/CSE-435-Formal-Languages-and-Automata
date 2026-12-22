# CSE 435 — 26 October 2026 lecture (transcript)

Automatic speech-to-text (whisper large-v3-turbo) of the Teams recording. The board content is in `2026-10-26-midterm-2024-solved-board.pdf`; this is the spoken part: the 2024 midterm solved live, plus exam coverage remarks. Expect recognition errors.


## Part 1

And then we also covered this non-regular languages chapter, which is about pumping LEMO for regular, not regular languages, but okay, well, okay, I think I'm in the wrong section. Okay, it's here, okay, push down automata, non-context, we skipped this chapter, remember, sorry, this chapter. We skipped this chapter, right, deterministic context-free languages, this is not covered, okay, it's not in the exam.

Some of you are asking about the coverage of the exam, it's all the, everywhere except 2.4, okay. Some of you are asking about the exam. Okay, I was talking about the coverage. And again, it's part one except 2.4. We didn't look at the thermistic context-free languages. And there are, of course, some exercises and problems after the chapters. And we can solve some questions from here.

And also, I have one of the previous series of exams. And we are going to also solve these. Maybe we can start from these because I think the coverage is the same as well. Because it's finishing with this question. Which is about context-free, non-context-free proof with Palmwick Lemma. So, I will start from the previous exam. Okay. Any questions about the exam until now?

Not yet, I think. Okay. And if you have questions, you can prepare them. We will try to solve them as well. Okay. So, let's start with this one. Let's select a nice color. Okay. Construct a DFA. I can see. Okay. Construct a DFA for the languages.

W. Such that W has an even number of zeros and contain at most two ones. Even number of zeros. So, even number of zeros. Is one condition. And there is an end in between. Okay. There is an end here. And then, we also want that it contains at most two ones. So, when you think about it. Okay. And a DFA is wanted.

It's not an NFA. It's a DFA. So, we can think about the state ideas. Right? What type of states do we need? Of course, by the way. Since there is an end in between. You can consider it like drawing a DFA here. Drawing a DFA here. And then, intersecting it here. It's maybe probably the most easiest way to attack it. I mean, if you.

Let's say if you were. Writing a code. That draws the DFA's of given languages. You would probably do it. I mean, if you. Let's say if you were. Writing a code. That draws the DFA's of given languages. You would probably do it. I mean, if you were. Let's say if you were. Writing a code.

That draws the DFA's of given languages. You would probably. Do it. I mean, if you. Let's say if you were. Writing a code. That draws the DFA's of given languages. writing a code that draws the DFA's of given languages, you would probably do it. I mean, since you have

very simple languages here and here, you would draw the DFA of both of them, and then you make the intersectional, you send them to the intersectional algorithm, since it's an anterior. But of course, I mean, you can do it however you want. Actually, in the exam, if you don't want to lose time by trying to get an idea, I mean, because it's not easy to get the

most efficient idea, so sometimes it's better to just draw the DFA's and intersect them. So even number of zeros is very easy because when you have, okay, you start with an even number of zeros when you start, and when you see a zero, you go to the odd number of zeros state, and then you go back and forth, and once doesn't change

anything, so with ones you stay wherever you are, and this is for this one, okay? And you also draw another DFA for the other one in a vertical fashion, contains at most two ones, so you are going to count once, so when you see a one, you are going to consider the first one. This is the second one, so at most two ones,

and when you see another one, you are going to go to a sink state, right, and you are going to stay here forever, and zeros isn't important here, so this is start state, and of course at most one, at most two ones is correct here, and also here, and still here, but this is not except, right,

and zeros will stay here and here, right, when you see a zero, you will stay there, and what you need to do here is just to intersect these, but by the way, let me okay, maybe I can drop the resolution resolution anyway, maybe I can just use this one, okay

we are, we can intersect these DFA's by drawing these here, and then this is the start state since this is the start state here, and this is the start state here, this one must be the start state, because it's the Cartesian of the start states, and except states will be this one, this one, and this one, so

since they are the intersection of the start states, and then you are going to fill the table accordingly, I mean if you see a one, you are going to go here, because this is staying where it is, and this is going down, so it's going to go down, for the zero, you are going to go this way, et cetera, right, you are going to just fill this and you are done

or you can actualize, I mean you can draw your DFA in a different fashion by just considering the two conditions at once let's say you start here, okay, I mean you probably are going to get the same idea here, because the idea is the same, but drawing it doesn't require to draw them separately and then make the

Cartesian, you are just you can just directly draw it by using this idea you can say, okay, let's call this an even zero state let's call this an odd zero state let's say, okay even zero, odd zero and then you can count count the number of ones in this direction so zero once one once

two once and more once, okay more once so when you see a one you can go down and when you see a zero you can go to the right so whenever you see a zero you change your column obviously

right because if it is odd it becomes even and if it is even it becomes odd when you see a zero and with everyone with everyone you see you go down obviously

wherever you are right because counting ones is downwards and in this whenever you come here you don't need to keep track of anything anymore because after this point

you can't accept because it's not at most two months now and this condition will make it false forever so this is this will be your sync state and these three are going to be your accept states

obviously because you want it even and you want at most two ones so making these accept states is obvious I think so this is your

start state right and these are the accept states and this is this is the picture I mean if you feel it you are going to get the same picture right I mean

it's kind of obvious but anyway and you you should make a final check to ensure that it's a DFA so for example in this state there is a zero here and there is a one here

so it's complete so there is a zero here and a one here it's also complete zero and one zero there is no one here as you see obviously you are going to take it also to here because

the number of ones exceed the upper bound at most two ones so it will also go here and this is also zero one this is also zero one right

and it's really a DFA DFA indeed right and you are done okay any questions here I like this state I mean if you

have something like the Cartesian idea here instead of drawing the DfAs and that intersect you can directly draw it

probably it's a little easier most of the time it's easy but sometimes this idea

becomes a little complicated so drawing these DfAs would make sense I mean in that case

but otherwise it's easy to just draw it right away I mean without drawing the individual DfAs to the

top and to the left anyway so let's continue with the other question then

where okay W's are binary strings right this binary strings where W is

a binary number divisible by 5 I think we didn't solve a

question like this before right maybe we can draw for 3 first

just as an exercise or maybe we can just I mean this is also easy divisible by

5 it looks maybe for some of you if you didn't see before this can

look like impossible right I mean how can you solve it for

0 1 0 1 this is 5 1 0 1 0 this

is 10 right 1 this is 15 and there's 20 this is

16 there's no 8 you have 4 and okay there's no 2

and there's no 1 okay this is 10 times 2 right anyway

this is 20 25 is something like 1 this is 24 now

and you just need a 1 here okay and it goes like

this and as you see it looks like there is no pattern

at all right there is no it looks like there is no

pattern I mean it looks kind of difficult to find a pattern

that matches all the all the strings like this right for example

okay 30 is easy because you just need to add a 0 after 15 but you get

the point I mean it's difficult to get an idea because maybe you can say you need to see

this 101 pattern and you can make a convolution kind of idea I mean

it's actually a convolution of 101 I mean if you see it as a digital

signal of 101 right 101 after all it's like a convolution of these signals

because even this one is like you need to write a few 101

here and there and then add them up right together of course

when you have too many 101 there are some carries around so it's still complicated

but it's actually something like that but anyway I mean I think

you get the point it looks difficult right this looks a little difficult

to just draw but the idea is easy the idea is very

easy when you think about just the states I mean the idea

okay the idea is that when you go from the first digit

to right you need to keep track of what's happening to the

number I mean and you need to look at the number in

modulo 5 obviously because you need 0 modulo 5 situation and for

example when you see a 1 here right it's just 1 modulo

5 right and when you see the 0 it becomes 2 modulo

5 why because it's 2 times this first number because you are

adding a 0 to the right it means doubling right so you

are going to double your number in modulo 5 anyway if it was

for example if it was 3 it's going to be 1 modulo 5 right when you add a 0 to

the end it's going to go to 1 state and if you add a 1 to the

right it's actually 2 times x plus 1 right I mean if you

see a 0 it is 2x if you see a 1 it's

2x plus 1 obviously right this is what happens to the number when

you add a 0 or 1 to the end of the number

right so now it's very easy because when you start okay this

is epsilon there no number here so you can't make an except

what you need to do is with a 0 you are going

to go to the 0 state 0 is divisible by 5 so

it should be an except and this is 0 modulo 5 state

let's draw all the other states as well so we have we

of course we need to have 5 states other than the state and this is

1 modulo 5 state this is 2 modulo 5 state this is

3 modulo 5 state and this is 4 modulo 5 state and

then with a 0 you are going to double your number so when you see

a 0 of course okay again we have a leading 0 problem here

but let's say we are accepting leading 0 let's say let's say

leading 0 is not important so you can stay here and then

when you see a 1 you are going to go to the

next state of wherever you go with 0 right so if you

go here with a 0 you need to go to here for

one because it should be one more than this state right so

if you when you double the number if it stays here when

you double and add one it should go to the next state

and it's going to be the same for all these other states

I mean for example if you are in 1 modulo 5 when you

see a 0 it should be 2 modulo 5 and if you see

a 1 it should be 3 modulo 5 right and it's similar for

2 if you see a 0 you need to double it so

you are going to go to 4 modulo 5 state and if you

see a 1 you are going to go to 5 modulo I mean

0 modulo 5 and then here if you see a 0 you

are going to go to 1 modulo 5 state obviously right and

if you see a 1 you are going to go to the

next one which is 2 modulo 5 this is always what happens

right I mean let's consider 8 for example right 8 is 3

modulo 5 right when you double it becomes 1 modulo 5 and

if you add 1 to the end which means doubling and adding

1 it is 17 which is 2 modulo 5 obviously that's why

we are drawing our lines here and here right this one and

this one okay so now for 3 okay we killed it this

is 4 now when you double the 4 it's 8 which is

3 modulo 5 so with a 0 you have to go to

here right because 8 is 8 is 3 modulo 5 and one

more it's 9 it's 4 modulo 5 and you see 1 we're

going to go to 4 modulo 5 state and this is your

DFA because of course it's indeed a DFA sorry with the one

here of course from the start state you need to go to

one state obviously because now it's one module that's the reason so

this is the final picture it's very easy I mean now I can see

that I mean whatever this number is you can draw the DFA divisible

by three okay have a star state and then draw three states

and go according to this idea and et cetera so that's easy idea

right divisible by five okay is it complicated or you fascinating guys yeah

I think so it looks difficult but once you understand this idea it becomes very easy some of you may

wonder what happens if you go back I mean let's say we see this number from

right to left let's say you may think like it should be

easier maybe but it depends I mean you need to look at the powers of two

I mean digits 2 to the power 1 2 to the power 2 to

the power 3 2 to the power 4 and then you need to look

at the modulos right now this is 1 this is 2 to

the power 2 is 4 2 to and then this is 1

and it cycles right now you have a period here 1 2

4 3 1 2 4 3 it's going to go like that

so what you need to do is with the first letter you are going to

change your number this much if it's a 1 or 0 if

it's a 0 and for this one you are going to change your

number with 2 ok let me try to explain what I mean you are going

to start with this let's say start state it's not a number yet

so you can't accept it again you see a 0 you accept

it if you see a 1 you reject you got a state

obviously because it's not divisible by 5 and then of course you

need to keep track of where you are in this period right I

mean you have a period of 4 and you need to keep

track of which one you are in ok for example when you

are here or when you are here it's you should be in

the same mental state right because the number you are going to

add if you see 1 is the same you are going to

add 1 and again for example when you are here and when

you are here in 2 to the power of 5 again you

should be in the same mental state because you are going to

add a 2 here or here like this is 32 for example

and 2 modulo 5 again since it's going to cycle so it

goes like that I mean you have the same number here and

here and finally you have the same number here and here and

then it's going to cycle right obviously so what this means is

that you need to also keep track of the place you are

in this period so you probably you need to have four layers

in your DFA and you should draw it like that I mean

let me try to explain what I mean if I have empty

space I would draw it but if I open a new one

do I delete this one okay let me open okay it's going

to close this one I don't want to close it so let's

throw it after that okay maybe when we give a break you can just try

to do it yourself and at the end I'm going to solve

it okay let me write our notes to be other direction let's

say let's remember what we are going to do at the end okay do

you have a question about this one that's all is initial state

is necessary because initial state is necessary because epsilon cannot be accepted

it's not a number yes that's right so that's why we do

not accept it if we can determine a period based on the

inherent properties we can draw anything I guess yes that's right I

mean exponential numbers like I mean when you take a number like two and

take its exponents one by one it's going to cycle in any modulo in some of

I mean of course for some modulos it's going to stack with zero for example if

you look at this in modulo 16 obviously after 16 it's going

to stay zero forever but other than that I let's say okay

when the numbers are co-prime it was a theorem or something like that it's going to stay

repeating itself forever so okay let's draw some NFAs now W is an

element of ABC star the size is at least two and the

last two symbols of W are the same last two symbols are

the same now if you were to draw the DFA of this

it would be very complicated but when you have an NFA it's

very easy it's very easy you are going to start with a

star state and in the star state you can take everything right

because you just care about how it finishes the last two symbols

okay the last you just care about the last two symbols and

you want them to be the same I mean it's going to

end like AA or it's going to end like BB or it's

going to okay what you are going to do is you will

you can say something like this you can say AA and finish

okay and BB and finish and CC and finish pretty easy right

so that's it this is NFA you don't need to draw anything here because this is

not a DFA you don't need to draw anything else here and

that's the magic here because since you don't need to have transitions

here this acts automatically like an ending point and the last two

things you see is automatically it's going to be the last things you

can see and thanks to non-determinism everything is going to go to here okay

other than that for example when you have a string like A

B C let's say what happens in this NFA is for example

let's say when you see this A let's say you go here

right and you are stuck here because there is no B in

the input or let's say sorry by the way of course we

are going to write ABC here of course not 0 1 if you

see A when you see the A and B you can do

something like you can you can stay here with an A and

you can go to here with the B but again you are

going to stuck because there is no C here right or another

thing you can do is you can take this A take this

B here and then with the C you can go to here

and you can go to here and you can finish it successfully

and you can accept right and by non-determinism this is what you

need to do I mean all the possible computations when you look

at all the possible computations the only the only ones that are

not degenerate I mean okay obviously I mean when you look at

this NFA cleverly I mean you can see that the last whatever

I mean in any in any accepting computation you need to end

here right and in any accepting path what I mean you need

to see AA BB or CC at the end there is no way there

is no other way I mean right so the only way to accept

a string like this is you are going to just use the

start state for all the numbers all the let's say characters before

and you are going to hope that these two will be the

same and you can go from the start state to the accept

state right this is the only way to accept and it's obviously correct I

mean anyway I probably all of you understood this anyway but I I'm

just trying to explain more and more to make sure that everybody

is on the same page anyway so I can maybe stop here

and ask whether you have a question if can we have a

point decrement instead of having a tot what's a tot holding total

decrement you are asking about the previous question I didn't get the

question I think can we have point decrement point decrement instead of

holding tot for the other questions should this one we are not

holding the total less points into hopefully okay you are okay this

one I did not read this one so I didn't understood construct

NFA for the language use as few states as you can obviously

right because that's the good thing about NFA is they can have

very few states if you draw an NFA with a number of

states I mean it's not really it doesn't make sense right so

we want to make it cleverly right efficiently if you get full

score every extra state holds your score of course it's a little scary

because even though for example you get this you can't make sure

that's the fused one maybe right so I mean you need to

trust yourself when you draw it I mean when you look at

this maybe you can get rid of another state maybe not halving

is it can be harsh really but let's keep it like that

probably I'll have a question like this in the midterm too and probably

again we are going to have a halving yeah less points yeah

maybe cutting three points for two points for each extra state I

don't know but the thing is I mean the reason why I

hold it is because drawing this NFE is not difficult anyway I

mean it's not really worth 10 points probably I mean making it

few states is the actual difficult thing here I mean that's the

fun part I mean right anyway so let's go with the other

question by the way let's also think about how we can make sure

that this is the few states right for example okay you need

to have an XF state you need to have a sorry start

state XF state they need to be different right because W must

be at least two so it should be something like that and

I remember by the way in this exam some of the students draw

something like this a b cc this was this was like okay

this is also correct right I mean if you also add this one this is

also correct but you need to see that I mean these states

can be merged right I mean you can merge them because when you

come here it's an ending point there is nothing to do anymore

and this is the same and this is the same so I

mean you can see that these states must be merged I mean

you can only have only one state instead right like this is

like a trap I mean this is two extra states and your

points is I mean quarter let's say one divided by four this

is around 2.5 points it's harsh yeah it looks harsh for a correct answer

I mean you may have a point but I don't know I

don't really remember what I did for this kind of answers probably

I didn't give 2.5 probably higher because at least it's correct I mean

you can just you may not see I mean these can be

merged but I want you to be aware of the number of

states I mean you must have a concern to make them fused

okay that's my point I mean when you draw this you don't

need to look at I mean only whether it's correct or not

you need to also consider whether it's the best one or not

okay that's my idea I want you to have a concern about this

efficiency or less number of state idea it must be a concern

that's my point anyway so the second question a is w is

a string that consists of a c g and t where the

symbols a and t alternate when the symbols c and g are

ignored i mean in a string i in complicated kind of language

like this i usually give an example to make sure everyone understands

for example it says this string and these strings they are all

elements of l but this one is not because at has two

consecutive a's it's not alternating a's and t's must alternate now when

you get rid of c's and g's c's and g's right you end up

with a t a t and it's not alternating so it's not

accepted but in other ones for example epsilon is it says star so

it can be epsilon a's and t's alternate when you don't have

anything this alternating isn't destroyed so it's still there so in this

kind of questions I especially want you to understand that epsilon should be

accepted okay even if I don't give this example you should be able to tell that this is this

epsilon is going to be accepted you shouldn't say there is no a and t so they are not alternating but it's not the point

I mean symbols a and t alternate for example for this one again there is no a's and t's there's only c and g there's no a and t right so

but there is no since there is no alternate there is no a and t there is no uh concern I mean you don't have any anything that that stops your

alternating through right there is nothing that destroys it so you can still consider they are alternating it's like

you know in maths zero is divisible by five et cetera you have things like that right it's similar like or maybe

I don't know if you have an even number of zeros for example when you say you still need to accept epsilon because there is no

zero and zero is an even number so it should be accepted something like that anyway okay a's and t's

must alternate by the way it can also be t t a t a t for example right this is also alternative it doesn't need to start with an a

they just need to alternate a and t alternate when the symbols c and g are ignored for example t a c t g this is also

an element of l because when you get rid of these ones you have t a t they're alternating so that's fine right

any questions here how about how points and gradient crosses and decrement I don't have a distinction like that okay

let's throw the DFA sorry NFA for this one how can we draw it for example it's

it's obvious that you are going to have c's and g's like this they are not going to change anything because they are just going to be ignored

there's no rule about c's and g's here right so you can readily I mean say that in any states you have you can draw these right

they are free okay you can see c's and g's everywhere around right but the thing is when you see an A the next thing

among A and T you need to see a T you don't see two A's right so you should be seeing something like this with an A you go to here

with a T you go to here right and c's and g's are free you can see see the


## Part 2

So this question, rule that the language 0 to k, 1 to m, 0 to n, and k is greater than m, greater than n, greater than 0 is not regular. I guess we solve the question like this. All right. So, rule that language, okay, we have seen a very similar example during the lecture. But anyway, I mean, this is not equal, we don't have any equal to here, so maybe it can give a new idea.

So we will start by writing our pump inclemma argument, right? Proof. Assume that, let's call this L. L is regular. So, by pumping lemma for regular languages, there exists a P element of positive integers, such that for all S element of L with size greater than or equal to P, we can split S into three pieces, as S is equal to x, y, z, such that the following conditions are met, are all met.

Done. Okay, okay. Let's see. And what are our conditions? One, for all I, greater than or equal to 0, x, y to i, z, are all elements of L. Two, this y part cannot be empty. And three, this x, y part must be within the first P characters. Okay, so, now we need to, now, let our string be what? As usual, we start with the most critical string. And, I mean, the easiest to get out of the language kind of string, okay?

So, for example, if you say something like 0 to 3P, 1 to 2P, 0 to P, this is, this is not a critical string. I mean, it's not easy to take this thing out of the language, I mean, by just pumping up or down, right? It's very difficult. So, it's not a good idea, okay? Instead, making it very critical, for example, like P plus 2, 1 to P plus 1, 0 to P, or maybe you can say P, P minus 1, P minus 2.

Doesn't matter, right? Setting up a string like this, which is very easy to get out of the language, it makes more sense, right? So, this is selectable because it's in our language. The K is greater than M, greater than N, so P plus 2, P plus 1, P, and the size is greater than P. It also obeys this rule too, right? The element of L, it's greater than, it's greater than, longer than P, but we can't split it into three pieces and satisfy all the rules because now, let's not write another now.

So, to satisfy conditions 2 and 3, so 2 and 3 says the XY part is going to be from the first P characters and Y cannot be empty. So, Y is going to be something like 0 to the K, right? 0 is equal to 0 to the K, K greater than or equal to 1, right? So, this is necessary to satisfy 2 and 3. And, of course, lying in the first zero segment or sequence, right?

So, it must be somewhere here, right? X must be somewhere here, Y must be within these zeros and the rest must be Z, right? This is the only situation you can have to satisfy 2 and 3. But, when we pumper down, what do you say? Yeah, that's right. Down, of course, down, because when you pump down, the number of zeros will decrease, and this string will no longer be in the language, obviously.

But, when we pump down, the new string is going to be 0 to P plus 2 minus K, 1 to P plus 1, 0 to P. So, the second element of L, since P plus 2 minus K is not greater than or less than or equal to P plus 1, right? Because, when you make the arrangement, it comes from the fact that when you cancel P's, cancel once, it's like 1 greater than or equal to K, and it's already guaranteed to satisfy conditions 1, 2, and 3, right?

So, L is not regular. QED, okay? Easy. Pumping them for regular languages are easy, actually. If you have any questions, you can just write or speak. That's it, I mean. Again, the principle is to have the most critical string you can have here, which you can easily get out of the language by pumping up or down. You need to make sure that it's going to go out.

That's the idea. Well, however the speed is done, it should go out of the language. And to do something like that, you need to select your string in a critical, I mean, you need to select a critical string. Anyway, I just wait, I'm waiting for some questions here. I mean, if you have any questions, because writing takes some time, so that's why I'm waiting.

Anyway, maybe we can see the question later and we can answer it. Now, we are going to draw a DFA and CFG. Our language is A to the K, B to the M, C to the N, such that all of them are non-zero, of course. I mean, in this kind of questions, this condition may not be given as well because you can't have a minus two AC, right? Anyway, K is greater than M plus N.

K is greater than M plus N. So, this A part must be longer than B's and C's combined, okay? So, this part is going to be greater than R equal to this part size-wise. How would you draw? No, not draw first. Let's talk about the CFG first. When you are drawing the context-free grammar, not drawing, writing the context-free grammar, usually, you need to think of the string like an onion, right?

What do I mean by onion? Like, let's say, A, A, A, A, B, B, C, C. You can have some extra A's if you want because that's still in the language, right? Like an onion because you can look at it like this, right? Also, it's like looking at it with a stack perspective, right? Because after all, you have a stack here in context-free, you have stacks. And this is a last-in-first-out kind of structure.

And this is a first-in-last-out, which means, right? So, when you see this, you can match it, not somebody here, but you can match it somebody here, right? Because it's a stack type of memory. If you are going to match something, you can match the outmost things together and innermost things together, for example, right? I mean, just thinking, okay?

So, that's why you need to look at these kinds of questions like an onion, like swan, katmanlı, and dıştan içe doğru. From the outmost layer to the innermost layer, you need to look at something in this fashion, I mean. So, what do I mean by looking like an onion? So, you need to try to match the outmost As with the Cs, the outmost Cs. And you need to go inside and inside with every step, right?

So, it's going to be something like this. A, something here, and C, right? And what am I going to write inside here? I need to allocate a variable name to match these As and Bs. After I'm done with Cs, let's say, after I'm done with the Cs, I will stay with this inner part, right? In which I need to match As and Bs. So, I'm going to give you a name for that.

Let's say B, right? We can say Epsilon. I mean, S can be Epsilon because that's also possible. Zero is greater than zero plus zero as possible. Epsilon. And after you match every C, you can see, you need to start matching Bs. For example, we can go to A, B, B, or Epsilon. Or maybe instead of Bs, you can write another variable name here. And that would be more clear because you can have extra As in the innermost part.

Because this is greater than or equal to. So, it can be greater so that you can have more As. So, after this A to B matching is done, you can still have some As. You need to also take care of them. So, maybe you can write A here. Right? As a variable. And then you can stop with an Epsilon. Or you can get some As. And that's it. Right? It's easy.

So, when you start with the start symbol, you can put some As and Cs in the outmost part. And then you can continue with a B where you can put some As and Bs again. Like, okay. When you are generating with this, S can go to A, B, C. And then, oh, by the way, I think I made an error here because you can only have one AC here. This needs to be recursive, obviously.

What do I need to do here? I can just, obviously, write C here. And C can go to A, C, C, or Epsilon. Right? The capital C in the middle. And small c here. This is a terminal C. This is a capital C. Okay? And variable name. This is the variable name C. Okay.

Now, A can go to A, C, C. This S can go to A, C, C. And then this C can go, it can produce more A, A, C. More ACs, right? A, A, A, C, C, C. And maybe now you can jump to, oh, okay. Now I can, how can I jump to B, right? Okay, let me write it from the beginning. I need to write down to this side, right? So, let me draw it from the start. Let's do it right, okay?

So, S should go to A. You can, actually, you can use S here. A, S, C. Or, after some point, you can continue with B, right? And B can go to A, A, B. And you can continue with A after some point. And A can go to A, A, or Epsilon, right? This should be correct, I think. Now, for example, by using this S variable, the start variable itself, you can add as many A's and C's you want to the sides.

And then after some point, this S is going to go to B, right? I mean, using this rule. And then, okay, let's say this is B. And then by using this B, okay. Okay, of course, this needs to be B, of course. Sorry for that again. So, you can add as many A, B matches as possible. You can A, A, A, B, B. Sorry, A, A, B, B, C, C, C. And you can continue with A, right?

And then you can add a few more extra A's if you want here, right? So, this way, the number of A's will be at least the number of B's and C's combined, right? So, this is how you can do it. I think I complicated things. I mean, it's easier than I explained actually, right? I mean, this is adding A, C matches. This is adding A, B matches inside it. And this is adding extra A's in the innermost part.

It's easy. You don't need an epsilon here, actually. Because if you want to produce epsilon, S can go to B, B can go to A, A can go to epsilon. And that's it. I mean, you don't need to write epsilon here. It's not necessary, I mean. You can write if you want. But it's not necessary. And similarly, this is here. It's not necessary here as well. Any questions here?

Okay. Maybe I can continue with the PDA. A PDA is very easy. When you think about the stack memory, you are going to put all the A's. As far as you see an A, you will put it here. And with every B, you are going to read it. And then for every C, you are going to pop them again. And you need to end up with some A's or dollar, right? That's the idea. So you start by adding a dollar to the stack, pushing a dollar.

And then in this state, you are going to, whenever you see an A, you are going to push an A to the stack. And once you are done, I'm going to use epsilon, epsilon, epsilon, epsilon here. Because although sometimes students want to also use this, it looks like an efficiency, right? I mean, processing some input or pushing something to stack or popping something from the stack in these jumping transitions.

It looks like an efficiency. But actually, efficiency is not our concern here. Coming up with a correct PDA is more important at this point. So we need to make sure that our PDA is correct here. So dividing everything apart is better, I think. Okay? So whenever you see a B, we are going to pop an A from the stack. And jump again. And sometimes students write the other pops here as well, whenever you see a C.

But if you do it like this, now you are allowing things like this, okay? A, A, B, C, B, C, B, right? This is also going to be accepted if you do it like this. But you don't want to accept this because B's must come before C's, okay? They cannot alternate. If you do it like this, they cannot alternate, right? So that would be false, okay? So this is not correct, okay?

So you need to go to a new state, making sure that now you are done with the B's. And then you are going to pop A's for C's here. And then you are going to... Yeah, now you can just... Actually, for reading the extra A's, you need another state. I don't know, maybe... This is usually not considered as a valid PDA, by the way. Let me write it. When you push it, by popping an A, you may think like this is a possible PDA, right?

Or epsilon, dollar, epsilon. If you write both of them to here, to this transition, it looks like it's correct. Because I don't know, it means like I don't care whether I pop an A or dollar, as long as I'm finished, there is no C, it's okay, right? But it's not really a complete PDA. First of all, your input may not be finished here. There must be more A's coming, right?

So, I mean, you didn't process all your input yet, probably. So, to make sure this is correct, okay, you need to finish it properly. And it's done by properly going to a new state, reading all the... I mean, sorry, without seeing anything, pop all the A's, right? Pop all the A's without seeing anything. And then, read your dollar, epsilon, dollar, epsilon, okay?

And finish properly. This is a proper PDA, okay? No need for interesting things around, okay? Just make it plain and simple, you know? I mean, push A's, pop A's, pop A's for B's. Pop C's, sorry, pop A's for C's, pop extra A's, and finish. Plain and simple, you know? That's what you need to do, actually. Don't play with the PDA too much. I mean, don't write...

I mean, sometimes, maybe it may be a good idea to write, but that's an unnecessary complication. For example, if you say, for example, let me also write C A epsilon here, right? But you need to be careful because the number of C's can be zero as well. Now, to jump here, you need to see a C from the input. And that would make your PDA wrong, okay? So that's why I want you to just keep things simple, okay?

Keep it simple. Keep it so simple that it's obviously correct, okay? That's the idea. Okay. Do you have any questions here? Not familiar with it? Okay. I mean, you can solve some questions and become familiar. Okay. So, CFG, PDA is okay. Now, the most interesting part. Non-contextual, I mean, pumping lemma for non-regular languages.

No, sorry. Contextual languages. Zero to m, one to n, zero to k. And k is equal to n times n. Wow. There's a multiplication here. k is equal to m times n. So, you need to remember how many zeros you see, how many ones you see. And actually, it's very unlucky because when I'm saying, let's say I'm telling you zero, zero, zero, zero, zero, and then one, one, one, one, one, one.

And you counted all zeros, counted all ones. You can't make a arithmetic computation here. That's unlucky, okay? Sorry. In this kind of computation, you can say, okay, wait, wait a minute. I'm just multiplying them. You can't say this, okay? The only thing you can do is like simple, you can't even make an addition, okay? Not even multiplication, but I mean, not even an addition.

You can't do any arithmetic computation. That's not possible. You can only use a stack, but how are you going to do that? For example, to make a multiplication kind of thing, for example, maybe for this one, you need to go here and push another thing for everyone, and then come here and push this many things to the stack as well. Come back here, right?

You need to do something like that, but that's not possible too, because there's no going back and forth here. That's not possible. Obviously, I mean, this is not context-free. I mean, this is not even, this may not even be regular. I mean, I don't, okay, okay, it's not even context-free. It can't be regular anyway. So, sorry for, but how are we going to prove it?

So, proof. Assume that L is context-free. Then, by pumping lemma for context-free languages, there must exist a P, which is an element of positive positive integers such that for, so I don't need to write this for, because it's already called for all. For all, such that for all S, element of L, with a size greater than or equal to P, S can be split into three, not three, five pieces, as S is equal to U, sorry, S is equal to U, V, X, Y, and Z, such that all following three conditions are met.

So, one, for all I, greater than or equal to zero, U, V, I, X, Y, I, Z, I'm still an element of L. Two, the pumping part, V, V, Y, cannot be empty. Three, this V, X, Y part, the part where you choose V, V, and Y, within, cannot be longer than P. So, now, let S be, let S be what? For example, let me give you this example, one to P, zero to P. So, one times P is equal to P.

I mean, M times N must be equal to K. So, there's a one here, there's an invisible one here, right? So, one times P is P. So, this is an element of L. It is longer than P. So, it's a selectable string, right? Selectable string. What do you think? Can I use this one? It will be easier to learn NFAs. Yeah. Learning NFAs is more difficult than learning PDS, because once you learn the NFAs,

PDAs is not, they are not a big deal. Anyway. But what, PD, it's the PD, the PD, the PD, which state the PD, we don't have a state concern in PDAs, okay? Just forget about it. We don't have anything like that. It's unlike NFAs. We don't need to, I mean, having a less number of states in NFA, NFA can make sense. Why? Because, let's say, you need to implement a system like that.

And you need, after all, you will need a DFA. Because you can't actualize non-deterministic computation easily in a computer. So, you need deterministic computation. So, you need a DFA. And if the language is complicated, maybe a good idea is to find an NFA and then turn it into a DFA. And as you remember, the number of states in a DFA, number of states in a DFA, number of states in a DFA, is equal to, I mean, not equal to, but less than or equal to 2 to the number of states in the NFA, right?

So, the number, the fewer states you get in an NFA, it's easier to turn it into a DFA. Because if you have two, three states in the NFA, you are going to have eight states in the DFA, right? If you have four states, now you have 16. It's a problem. It's doubles, right? So, that's why maybe, that's why I'm holding your grade. And that makes sense. This is exponential.

So, this must be also exponential, right? The grade drop, right? So, that's the idea, right? I think you got the point here. But for PDAs, I mean, we don't have such a concern most of the time because we are not going to turn it into the deterministic version. The computation is already complicated here. I mean, it's not, we don't have a concern about number of states here.

So, just don't bother, okay? Okay. Let's turn back to our question. Maybe you were thinking about whether we can use this string or not. Can we use this string? Let me open a poll again. Yes, no. Can we use? It's very easy. No, because satisfying three? Yeah, no, no. No, because simply stated, when you select Vs from here and Ys from here, and increase the

number of ones and zeros at the same time, and let's say this becomes P plus one, P plus one, et cetera, you can keep it, right? You can keep it in the language forever, right? So, it's very easy. How about when you have something like this? Again, the problem is when V is equal to, let's say, one, and Y is equal to 00, right? And selected from here, this is selected from here, right?

It's something like 00, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0. And two times the number of ones, right? And let's say V is this one. And let's say, for example, Y is these two zeros, right? And let's say X is here, whatever. I mean, you can just fill the rest. Now, when you pump up this one and these two zeros, again, the computation will be, I mean, the multiplication will halt, right?

Forever. Because two times the number of, there's two things here. It was P and 2P. Of course, by the way, we need to have 2P here, obviously. And it becomes P plus 1, this becomes 2P plus 2. It becomes P plus 2, this becomes 2P plus 4, et cetera, right? Because you are increasing this by 2, increasing this by 1. Again, we can't have something like this, right?

So what are we going to do? What's the problem here? And how can we get rid of this problem? Zero to P? Oh, yeah, that's right. Obviously, because the problem here is that this is so short that we can, we can satisfy the multiplication forever, right? This is so short. It's just two. So we can select one 1 and two zeros here, just next to each other.

And we can satisfy the multiplication forever. If you make three, again, I mean, of course, we are just assuming that P is a large number, probably. P may be a large number, like, I don't know, 100, whatever. But if you make this parametric to P again, let's say, instead of selecting it like this, if you select the number of zeros sufficiently enough, let's say P, now it's not possible.

This is an element of L, this is greater than P, so it's selectable. Indeed, right? Now we can make an argument and show that whatever we do, it's going to go out of the language, because the thing is, even if you take one 1 here, you need to take P zeros here. And in total, it's going to be 1 plus P, and you can't take 1 plus P because of this rule, okay?

Because the length of V will be 1, and the length of Y will be P, and even if X is 0, the total is going to be P plus 1, and it's going to be longer than P. So, this third one is going to save us, okay? So, now we have the idea in general, and how can we write it formally? Okay, how can we turn our idea into mathematical language here? Let's look at, okay, note that to keep the multiplication, correct, to satisfy, condition, condition 1 forever, right?

In order to keep the multiplication correct, forever, we, need, to, select, V, from, one sequence, and Y, from, the,

second, zero sequence, right? So, isn't it like that? So, what do I mean here? So, we have a 00000 sequence, one, one, one, one, one, one, one, one sequence, and another 00000, which is much longer. This is, there are P zeros here.

There are P ones here, there are P square zeros here. So, to keep the multiplication correct, what we said is, we need to select V from here, and Y from here, right? Otherwise, it's impossible. It's easy to see. I mean, if you see V from here, Y from here, obviously, when you increase, I mean, you can't keep the multiplication correct, because when you multiply these, it should be equal to this one.

So, if you increase in one side, obviously, it's not, it's not going to hold, right? So, obviously, whatever, the only thing you can do is increase somewhere from here and somewhere from here, obviously. So, that's why. But we need to select V from the one sequence, here, and Y from the second zero sequence. Second zero sequence is this one, right? This is the first zero sequence, this is the second zero sequence.

Okay. And the number of V, sorry, the length of, and the length of V, Okay. The length of Y, right? This is very easy, because for everyone you have here, you need to have one sequence. This is the second zero sequence. It's the second zero sequence. This is the second zero sequence. is equal to the length of y's, okay? The length of y, right? It's very easy because for every one you have here, you need to have p zeros here

because it's going to be multiplied by p, right? Every one increase in this side will cause a p increase on the right side, right? Right-hand side. So this should be the case. But due to condition two, v and y cannot be zero at the same time. Therefore, the minimum, the minimum possible lengths are v is equal to 1, y is equal to p.

But then condition three is no longer met. which means because vxy is greater than p plus 1 now because this is 1, this is p. You don't even need an x here, right? Even if x is empty, even if x is empty, it's still greater than p plus 1. Therefore, we are done. l is not context three. qed, okay? So, I mean, this proof can be written in a different, in several ways.

You can make your argument in a lot of different ways, but it must be valid. It must be valid. I mean, it must be guaranteeing that however you split, it's going to go out of the language, whatever you do. Okay, this is the general idea. Let me write it here so that when you are studying to the exam. So, after you selected s you must, must, must guarantee, must guarantee, that however the split is done, the string will eventually go out of the language,

the string will eventually go out of the language, and the string will eventually go out of the language, the string will eventually go out of the language, the string will continue to, the string will eventually go out of the language, it doesn't go out of the language, so they eliminate, I don't know, they stop there, but the thing is, you need to look at the situation case by case, and you need to show that, for every split,

it goes out of the language. Okay. "Should we always write, assume that part during the exam conditions?" actually yes, because I'm also writing it down. Of course, in most of the questions, I was just copying and pasting it, but, I mean, to make it a complete proof,

you should write it, and it is important because writing in a mathematical manner is an important skill actually, okay? Writing things clearly, it's a way of making a composition, right? It's just an exercise of doing that, actually. It's like you, you shouldn't see it as a memorization. I don't, I don't consider myself to like memorize this.

I usually write it in different ways. I assume that L is context-free. Sometimes I write then by pumping lemma, sometimes I write pumping lemma requires that, there should be a P, non-negative P. I don't know. Because I know the idea, okay? And, so whenever, so there's a flow of ideas here. if the language is context-free,

then pumping lemma tells us something exists, such that for every string greater, longer than this, whatever this number was, right? If I select the string longer than that, it should always be possible to split this into five pieces, and such and such, okay? I mean, this is, this is about knowing the theorem, okay? This is knowing the theorem, and you can write it in any way you want.

For example, you can maybe, if you can come up with a very short version of, expressing this theorem, and you can, somehow write it, it's also possible. I mean, I don't, I don't care too much, but, mathematical texts are written,

usually written, in such a way that, everybody can understand. I mean, it, of course, everybody, who has, a certain level of mathematical, literacy, okay? They should be,

able to understand your proof, okay? That's the idea, I mean. And, for example, I mean, it can be a mathematician, working in a different field, that, they should also understand this, okay?

That's the idea. Mathematics is a common language, okay? What we are doing here, is actually gaining some mathematical literacy. That's the important thing here, actually. It should, maybe it looks like it's not so important, but it is important, okay? It's very important.

As I usually tell you, it's about composition. It's about bringing ideas together, in a nice flow of, in a nice, let me say, in a nice flow, okay? In a flow, like, like a dependency graph, right?

I mean, everything you set, should be, easy to understand from the previous part, okay? That's, so that's a good flow. If, if you are telling something, and it's not understandable from what you said before, it's not a good composition. It's not,

it's a bad composition, right? It's, it's similar everywhere. I mean, even if you write a novel for, I don't know, it's maybe, of course, in some novels, in some, in some movies,

for example, scripting secret, to make it, I don't know, interesting plot. But it's, of course, in math, we don't have that. We, we, everything must be clear.

Everything must be understandable. When you come to some certain point, everything, you need to be able to understand everything before, okay? And you need to be, you need to be ready to understand what's coming next, for example. Okay, that's the idea. Anyway, I think I made myself clear enough.

Yes, when earned doctorate, he gained the ability to copy. Ah, yeah. Yeah. Okay. Any questions here? Maybe, we had a, we had a question to solve from the first one, the 2b, in other direction,

other direction also. Yeah, maybe we can also draw this. Let me, do we have any empty space around? Yeah, maybe we can use this space. to be, divisible by, 5, right, to left direction.

So, 2 to the 1, 2 to the 0 is equal to 1, 2 to the 1, is equal to 2, 2 to the 3 is equal to 3, and 2 to the 4 is equal to 3, and 2 to the 4 is equal to 1 again. So, this is, this is period here. This is our period.

Bir dakika, niye 3 oluyor? 2 to the 2, 2 to the 3 is equal to 3, and 2 to the 4 is equal to 1 again. So, this is, this is period here. This is our period. Bir dakika, niye 3 oluyor? Çok mu kısa oldu?

Yukarıda da mı öyleydi? Bir şey mi yanlış yaptım? 2 üzeri 2, 2 üzeri 2 mi atladım ben? Ha, 2 üzeri 2 atlamışım ya. Biliyorum niye kadar kısa. Okey. Sorry. 2 to the 2 is equal to 4, 2 to the 3 is equal to 8, and 2 to the 4 is equal to 1,

and it cycles from now on. So, we have a period of 4. So, it should be something like this. Modulo 5, the value, value, value in modulo 5, can be checked, I mean, can be kept in this direction.

So, actually, we need 20 states here. If I'm not thinking wrong. So, let me write, at least draw it, to give you the idea. I'm not sure I'm doing it correctly, by the way. I'm just trying. probably it's,

it should be correct. value in modulo 5. So, these are going to be except states, since we want divisible by 5. 0, 1, 2, 3, and 4. value in modulo 5. So,

these are going to be except states, since we want divisible by 5. 0, 1, 2, 3, and 4. value. value in modulo 5. So, these are going to be except states, since we want divisible by 5.

0, 1, 2, 3, and 4. value in modulo 5. So, these are going to be except states, since we want divisible by 5. 0, 1, 2,

3, and 4. value. So, you need another stat state for this. 0. Oh, 0 is not going to take you to this state. place in the period. So, since we are going to right to left. So,

for example, when you have 10, this 0, here, will take you to, this is 2 to the 0, 2 to the 1, 2 to the 2, 2 to the 3. And, okay. The next thing you will see will be 2 to the 1.

So, let me write also, 2 to the 0, 2 to the 1, 2 to the 2, 2 to the 3. So, it's going to take you to here. Okay. 0 will take you to here. And, 1 will take you to here.

Okay. In this picture, every single transition, will go one down. Because, whenever you see a new character, it's going to, you are going to move, one down. Or, if you are here, you are going to go,

to the top, top one. Okay. So, for example, okay. Zero. Now, when you see a one, since you are in the one's digit. Right. It increases the number by two. If you see a one.

Right. I mean, if you see a one, it's going to increase. Actually, you can fill this table very easily. You don't need to even consider anything at all. If you are in this row, if you are in this row, when you see a zero, you are just going to go downstairs, because the value doesn't change.

Okay. When you see a zero, the value doesn't change. Right. Yeah. That's it. Yeah. That's it. And if you see a one, the value will increase by one. It's always going to go like this. Right.

Obviously. And if you are in the second row, if you are in the second row, again, seeing a zero, by the way, seeing a zero will always take you to downstairs. Right. Like this, because the number will not change. I mean, let's say you are seeing a number here.

Right. One, one, one. Now, when you see a zero here, it doesn't change. Right. So that's why you are, you are still in the same module five. Uh, uh, column. So.

Zero will take you about, but since now you are in two to the one. Row. Everyone is going to increase your number by two. Right. Now. It's going to go like this. Right. This one will go to here. Right. And this one will go to here. Okay.

And now. In the next row. Everyone. Since this is four. Everyone. We'll go. We'll take you to four. Uh, the, I mean, the fourth next one, because it's going to increase by four.

So this one will go to here. Actually, increasing by four means decreasing by one. In module of five. So the others will, will go like this. Right. Okay. So, this one will go to here. Actually increasing by four means decreasing by one. In module of five.

We'll go like this. Right. One, one, one. Okay. And zeros will, of course, zeros will go down stays again. Zero. And now the, finally,

if you are in the bottom row. Right. Again, zeros will take you to here. Zero. And zero. And what happens when you, when you see a one in these positions. Since two to the three, the power of three is eight. And it's three module of five. It's eight.

Eight is three module of five. So it's increasing by three. So it's going to take you to, to here. Right. Three. The picture is now complicated, but I think you get the idea. Right. Three here. And three here. Right.

So not three. Of course, when you see a one, you go to. Of course, it's not three. You can see a three in a binary number. Okay. One. When you see a one, you go like this. Okay.

Easy. This is complicated, but easy. I mean, okay. Now, for example, let's say, you see, just let's see, try to, try to see whether this works in an example.

For example, let's see, we have a number one, zero, one, zero. Let's say it's 10, right? 10 is divisible by five. Binary. Okay. So,

of course, we are going to look from, in this direction. So when you see a zero, you are going to go to this, this, this state. And then you are going to see a one. You are going to go to this state, right? You are going to see a zero. You are going to go to this state.

And you are going to, when you see a one, you are going to go to this state. And you are going to, when you see a one, you are going to go to this state. And it's an exception. And this is a surprise because, I mean, our DFA is correct. Okay. Although it looks complicated,

the idea is very simple. Right? And it works. I mean, it's a correct DFA. Maybe it can be minimized. Minimized. Probably. I mean, when you minimize, you are probably going to get the smaller one. I don't know.

So we get, the terms, do we, because, all of them has a different idea. I mean, whenever you are, for example, this state, this particular state, is different than other states. Because,

when I'm here, I know that, the, the value, I mean, the value, at this part of my string, is 3, modulo 5. Right? It means, this,

this part of the string, is 3, modulo 5. And, the, this, this next digit, that I'm going to take, will increase, my number by 2. I mean, it's,

in a column like that. It's, it's, I'm here in the period, period, okay? I'm at this point in my period. or let, let me say, I'm in this point in my period. So, so, this is mentally different from every other state.

Probably, it may not be minimized. I mean, this can be minimal. Although, it looks complicated than too many states, it may be the minimal DFA. I, I will, I will suspect that it can be minimized. Do you have any questions about this? It looks complicated.

I know. But, what we did, was clear, I guess, because, as I said, I mean, we are going to write, right, right direction. And,

every, next digit, as I go in this direction, has a different behavior. And, every, next digit, as I go in this direction, it has a different behavior. And, every, next digit,

as I go in this direction, to, to module five of my number, right. But, luckily, it repeats itself. It is a period after some point. So, when you come to, to, to the four,

it's equal to the, to the zero situation. So, I can keep my, DFA finite. Right. So, it, it's going to cycle. So, the, the behavior here,

is the same as the behavior here. Okay. That's the good thing. Okay. So, when, when I see a one here, or when I see a one here, the increase in my number, will be the same, modulo five. And,

that's the good thing. Okay. That's why I can, just, turn around to here, and, keep my, DFA finite. Actually, a DFA must be finite, and there is no, infinite DFA.

That's why I can't draw the DFA, in other words. Okay. If I didn't have, so, if, if there is no cycle like this, I mean, if two to the, whenever, of course, it cannot be,

because, after all, in modulo five, you have, a finite number of, numbers, right? Zero to four. But, let's say, it's not, it's not cycling.

Let's say, it is irregular, irregularly changing, right? So, in that case, you can't, you can't draw a DFA, because, there is no turning back. You need a, you need a new row,

for every digit, right? So, it should, it wouldn't be possible. The good thing here is that, it cycles, okay, after some point. So, two to the five, is 32,

and the effect is same as two, because 32 is two, in modulo five. And, 64, and the effect of 64, is the same as four, in modulo five. Increasing by 64, or four, is the same modulo five. When you multiply again,

it's 128, it is three modulo five, and eight is also three modulo five, right? And, it goes like that, 256, is one modulo five, and two to zero, is also modulo, one modulo five. So,

this, cycling, is what makes this possible, okay? Beklerken, aynı zamanda, burada soru varsa da yazılsın diye bekliyorum zaten de, hani, bilmiyorum, yazmayı tercih ediyoruz. Aslında, mikrofon açıp konuşabilirsiniz ama,

yani, neyse. Yani, soru varsa, herhalde, birazdan, gelirdi diye bekliyorum. Yoksa, kapatacağım. neyse, neyse. we can't finish writing.

Generally, we discussed almost all the ideas about how to draw DFAs, NFAs, how to draw PDAs, how to write context-free grammars, how to make pumping lemma proofs, different kinds of ideas in proofs, I mean, like factorials, I don't know. How you can write your proof mathematically rigorous way, right? In such a way, I'm also, if I waste first 50 minutes of the exam trying to calm down, do you have any tips?

I don't know, I don't try to waste because, actually there is, I think there is no bonus here, but usually be aware that I'm usually giving a bonus for leaving early, maybe you remember it from discrete math, to make copying less usually. So, but, act cleverly, okay? I mean, don't leave too early and lose many points, okay? Because, sometimes you can solve some questions if you think hard, but of course, you need to...

and I don't want to do that but I don't want to do that but I don't want to do that I don't want to do that I don't want to do that I don't want to do that I don't want to do that I don't want to do that I don't want to do that I don't want to do that I want to do that I don't want to do that I don't want to do that I don't want to do that I don't want to do that I don't want to do that I don't want to It's not a good idea, it's not a good idea, it's not a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, it's a good idea, I mean, I mean, I mean, generally, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I mean, I You know, you've been able to use it, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years.

You've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years, you've been able to use it for 20 years.
