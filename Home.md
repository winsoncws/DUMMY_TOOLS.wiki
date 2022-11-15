# Welcome to the Biomind wiki!

![image info](../src/brain.jpg)

<img src=brain1>

here is the [brain][brain1]

[brain1]: ../src/brain.jpg

[[1][v1]]


[v1]: <https://stackoverflow.com/questions/41604263/how-do-i-display-local-image-in-markdown> "STACKING"

 
<a name="head">#Section</a>

$\sum_{n=1}^{10} n^2$ ____ $\int x^2 dx$

1 <a name="s1"></a>

2

3 [[ Click to next page | Subpage ]]

4 [[ Click to next page .md | Subpage.md ]]

5 [ work in Atom ]( Subpage )

6 [ work in Atom .md ]( Subpage.md )



# Another Header


7 go to <a href="#head">link</a>





----

### Company history

Technical Department is mainly categorised into 2 essential group:
- Machine Learning `(ML)` group, and Product Development `(PD)` group (previously known as Software Engineering group)

Singapore's Director of PD ( in chronological order )
- Benjamin Hon (director)
- Hiu Meng Xiong (deputy)
- Chai Wei Tah (director)

Cyber Security ( Product Testing )
- Ng Chiang Lin (lead)
- Truong Thanh Thai

their role includes understanding product use-case, creating threat model, performing penetration test, identifying security threat,  reporting penetration results, then fixing security threat.

Click <a href="threat">here</a> for more information about threat modelling.




----

There are several ML teams working in different projects, such as:

 group name   | main team members
------------- | -----------------
Brain-MRI     | Singapore
Brain-CT      | Beijing
Vessel-CTP    | Singapore
Vessel-CTA    | Beijing
Chest-CT      | Beijing
Breast-MR     | Beijing
Cardiac-MR    | Beijing
Cardiac-Ultrasound | Beijing



### MRI-Brain / Head-MR

This is the ML team involves in R&D related brain diseases, using MRI as imaging modality.

There are several MRI series (sometimes it is called MRI sequences from internet ). It can be understood as different configuration of the MRI imaging protocol which produce different MRI images.

Following <a href="https://radiopaedia.org/articles/mri-sequences-overview">radiopedia_link</a> and <a href="https://mriquestions.com/image-contrast-trte.html">mriquestions_link</a> provide brief explanation of how MRI works, and different types of MRI sequences.

the common MRI series we use in our training dataset is mostly

 MRI series name | radiology interpretation | remarks
---------------- | ------------------------ | -------
 T1              | use to examine patient's overall brain anatomy | not annotation, does not have in training labels
 T2              | use to detect anomaly ( lesion, stroke, etc )  | ground truth ( segmented and with type of disease )
 T1+TC (T1 contrast) | use to enhance lesion which is not highly intense in T1 | ground truth ( segmented and with type of disease )
 DWI             | use to measure `water diffusion` in the lesion to further different the types of cancer, or to detect `ischemic stroke` | not labelled. but labeled for stroke project


All our medical imaging data are stored inside server room in Beijing Tiantan Hospital.
Our company have 2 main GPU-training server, named `Davinci` and `Mozi` (`墨子`).
You have to apply user account to remotely access those servers.
Click <a href="here">here</a> for steps to access Tiantan Hospital's GPU-server from Singapore office.


Our Brain-MRI imaging data is mostly stored under `/data/brainmri/clean_data***` (mainly for brain lesion)and `/data/SVD/` (small vessel disease e.g. Infarction, Lacune, Microbleed)

For `brain acute infarction` project, Tiantan hospital has a large collection of imaging data (<a name="cnsr3" href="https://svn.bmj.com/content/4/3/158">CNSR-3</a>) in their own repository.

<a href="#cnsr3">cnsr</a>

The dateset does not belong to our company, so, you will need approval from the hospital to access the data via their Remote Desktop.
The physician who was working with us on CNSR3 model training and publication is Dr Duan Yunyun (段云云). Our colleague who use CNSR3 to train infarction segmentation model is Ravi_Manekiran. Colleagues who worked with Dr Duan on her manuscript is ZhangQiang (张强) and Ravi_Manekiran.

After logged-in into RemoteDesktop (Alicloud or Tiantan VPN Desktop)
The IP address for possible servers:

Name    | IP             | Note
----    | --             | ----
Davinci | 10.100.201.11  | for model training (linux terminal)
Mozi    | 172.30.128.32  | for model training (job scheduler)
128     | 10.100.201.128 | (TRT) for integration development
112     | 10.100.201.112 | QA-Server (biomind : biomind@123)

![image info](../src/brain.jpg)




