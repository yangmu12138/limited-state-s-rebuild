# limited-state-s-rebuild
Why exited models can't steer the robots so well ? The main reason is that the states what we use are static , once be decided , they do never change again , so i start this project to create dynamic states .



For that the series of generation models about Transformer can work so well , actually can be explained through State . When we create a State Space through Word Embedding by using efficient Human Language , every small state in state space actually will be distributed according to the relationship with other states . This kind of distribution based on probability can make more sense , bacause when we try to combine these small states into a big state lump , it'll help us save more time .

So what Attention have done for the next ? The process is about that , when it try to transform the small states into a new same size vector that stand for it's relationships with other states in state space , actually we've got a new state that combined more information , we can also call it a state combination . And what more amazing is that , the new vector that carry the new state got no any change in size , so as to say it had made more information's combination without changing the size . After it , all the trainings surround it all be used to  get the probabilities about the flowing between different states . When we met a problem , actually it equals mark a point or an area in state space , and what the model need to do is to link related states in order to encircle the area of the problem , so as to clear the uncertainty in that area . This kind of ability that try to link different states toward one point in state space actually can be seems as one kind of Logic  . Of cource , about Logic actually it has another type : when the states about the problem don't belong to the state space , in this time what we need is try to create or discover some new states in order to expand the state space , and finally got the unknown area about the problem .

<img width="395" height="280" alt="屏幕截图 2026-02-14 101201" src="https://github.com/user-attachments/assets/34921ee3-8053-4e39-8fe1-85c86e6b659b" />

But what we need to notice is that this kind of state space based on Human Language is more like a static state space , and based on it , the combined states through Attention is also static . As to say when the state space is decided , it can change anymore . And also in it every states is static , for that they can stand for one case of information accurate , but this kind of accurateness can also limit more possibilities . In ideal status , in the process about finding the area about the problems in state space , what we real need is a kind of relatively vague state . Just when we clearly encircle the area about the problem , then we need to map these vague states into accurate information . And these relatively indefinite states need hold the ability about dynamic growing , each state can constantly evolving through receiving more information , so they can analogously stand for more similar information .

Another weakness about Human Language is that the information it carrys is not enough when it need to know about the real World , Human Language more like a instruction book . Although in some degree , Human Language carrys the first kind of ability about Logic , but due to the lack of information and the limitation from static state space ,that's really hard for it to know about the real World . 

But of cource although we know there's still a long way before we create the real AGI , it don't mean AI's step will be stop . For that we already can create the state space through Human Language , it means every kind of game or job based on Human Language all can be replaced  by AI . Such as promgrammer , lawyer or other kind of similar jobs . And along with the quickly evolve about AI that it learned more skills about how to using Computer , the speed about this process will get quicker and quicker . 

In order to create the real AGI , maybe what we can only do is to make use of visual information in order to get the dynamic states ,  and at first it more just due to my instinct , but soon after it , i realize that , maybe i can't find other kind of state mode that more suit to carry the information . Actually what ever Language , voice , emotion , vibration or even the process about how force works , actually  all can be present through visual style . For the process about one thing's happen , usually we can use several kind of states to describe it , these states are paralleled . And for the process that the model to know about the world , use different states can help the model know more details about the World .

<img width="920" height="544" alt="屏幕截图 2026-02-14 102813" src="https://github.com/user-attachments/assets/2e92dbf0-5ea5-41e9-8319-c0efb013cf52" />

Refer to the process about how Attention model transform these small states into the  same sized combined states , when we try to combine several images into a big state , we need to keep the same size . And also consider that in latter operation we need to rebuild the original images , so maybe we need add position codings for basic images if we use transfomer to train them . Try to imagine that we have several images , through training , we'll combine these pictures into a special one that don't change the same size . At the same time, if this new picture can be almost rebuilt into the original pictures , actually it can be seems that we've got a new state . Same words, if we need some words to describe these pictures , actually what we need is a picture which include the words upon it . This picture will be get from several pictures that include the next layer's sentences that desassemble from it's paragraph . And if we try to rebuild them level by level , finally we'll got some pictures that just include original chars , so it means this recursion must have a limitation . Once the rebuilt pictures can't stand for any information or beyond the threshold that be used to help us solve problems , it means that the process to combine the states got the limitative point .

<img width="910" height="541" alt="屏幕截图 2026-02-14 110618" src="https://github.com/user-attachments/assets/3ce17e8a-295a-4c09-a36d-086f56343f9e" />

From the whole process about picture's rebuilt , we need two kinds of basic model , and both of them all need to hold the ability that can constantly learn new things . For these two models , one of them will in charge of combine or rebuild the pictures vaguely , to make it relatively vague actually is a basic premise to get dynamic status , because finally what we need is a kind of state that can be constantly finetune , constantly learn new things and can stand for more similar states . Another type , will put more attention to rebuild the details about the picture , it'll try to rebuild the combined states into original ones and even draw more details than it's original like , so as to be more useful when it be used in object recognition or object location .

<img width="481" height="242" alt="屏幕截图 2026-03-17 201407" src="https://github.com/user-attachments/assets/805a6f7b-019c-4d6a-a95e-3128223f622b" />

Now it's time to see how these two kinds of model works : 

<img width="683" height="514" alt="屏幕截图 2026-03-17 203039" src="https://github.com/user-attachments/assets/f5108e10-08e7-4693-91e0-8e5a0c2cfb54" />

When the picture matrice flowed in , no matter it comes from a single picture or a picture sequence , at first the Unit Pool will add a new unit and process it to get a same sized new matric . While we get the new state , Unit Pool will campare it with the exited units that already be trained before .  If there's exit similar State , then the similar Unit (Status) will decide whether to finetune itself according to its needs . In another case , if there's don't exit similar Status , then the Unit Pool will add the new state into the Pool . So as to say , each Unit right here equals a State , it means the Learning process and final memory all be happened in one Unit . There's another point that i need to explain , that the Unit Pool will only save the biggest state . So in one small field ,  maybe finally there's only one state left .

From each combination about the State , especially when we try to combine the original  pictures into next-level's states , the units will permit another kind of unit to learn from it , and i call it the Detail-Unit . The Detail-Unit will be create just when there's something really important that need to learn or deepen more details , and the process of it will last more time and use more compute resource . 













