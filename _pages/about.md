---
title: The Lab
description: Interaction, Design, HCI, Haptics, VR, Digital Fabrication, Physical computing, Prototyping tools, KAIST, Korea, Hardware UX
keywords: HCI, Human-Computer Interaction, KAIST, Haptics, VR, Virtual Reality, Digital Fabrication, Physical Computing, Prototyping Tools, Mixed Reality, XR, Electronics, Hardware UX, Research Lab, Korea
author: Make Lab, KAIST
---

_make lab_ is a research group working in the field of Human-Computer Interaction (**HCI**), with the objective of creating novel _computationally augmented physical interactions_. We are in the department of [Industrial Design](http://id.kaist.ac.kr) at [KAIST](https://www.kaist.ac.kr/en/) (South Korea) and are a member of the [KAIST HCI group](https://hci.kaist.ac.kr). Our lab is a well-recognized and award-winning HCI lab in Korea working at the intersection of design and engineering. Please see our [publications](./publications.html).

<!-- <iframe width="560" height="315" src="https://www.youtube.com/embed/FaTROXhY3-A" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe> -->

<iframe width="560" height="315" src="https://www.youtube.com/embed/m3RzPM8SQnY?si=_wsC1Mv_UBPqoi9V" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

Rooted in user-centered experience design and with deep understanding and expertise in various engineering fields (computing, mechanical engineering, electronics), we explore emerging technologies aimed to _physically empower creativity_ and processes. As such, we blend physical and digital realms (hardware + software) that result in novel physical interactions with computers to foster creators and makers like us.

Current research topics are related to **novel tools for electronics**, **digital fabrication**, **mixed-reality (XR) interaction**, and **haptic or robotic interfaces**.

---

### Meet the team

{% assign prof = site.data.people[0] %}

<div class="container-fluid">
    <div class="row peopleContainer">
        <div class="col-lg-3 col-md-3 col-sm-3 text-center people">
            <div class="service-box">
                {% if prof.homepage %}
                <a href="{{ prof.homepage }}">
                    <img src="/images/people/{{ prof.name | append: '_' | append: prof.lastname | append: '.jpg' | downcase  }}"
                        alt="{{prof.name}}" class="rounded-circle profImage">
                </a>
                {% else %}
                    <img src="/images/people/{{ prof.name | append: '_' | append: prof.lastname | append: '.jpg' | downcase  }}"
                        alt="{{prof.name}}" class="rounded-circle profImage">
                {% endif %}
                <h6>{{prof.name}}<br>{{prof.lastname}}</h6>
                <b>{{prof.position}}<br>Director</b>
                <div class="icons">
                    {% if prof.homepage %}<a href="{{prof.homepage}}"><i class="fas fa-home" aria-hidden="true"></i></a>
                    {% endif %}
                    {% if prof.github %}
                    <a href="http://github.com/{{prof.github}}"><i class="fab fa-github" aria-hidden="true"></i></a>
                    {% endif %}
                    {% if prof.twitter %}
                    <a href="https://www.twitter.com/{{prof.twitter}}"><i class="fab fa-x-twitter" aria-hidden="true"></i></a>
                    {%endif%}
                    {% if prof.facebook %}
                    <a href="https://www.facebook.com/{{prof.facebook}}"><i class="fab fa-facebook" aria-hidden="true"></i></a>
                    {%endif%}
                    {% if prof.scholar %}
                    <a href="https://scholar.google.co.kr/citations?user={{prof.scholar}}"><i class="fas fa-graduation-cap" aria-hidden="true"></i></a>
                    {% endif %}
                    {% if prof.email %}
                    <a href="mailto:{{ prof.email }}" class="js-no-ajax" aria-label="Email {{ prof.name }}">
                        <i class="fas fa-envelope"></i>
                    </a>
                    {% endif %}
                </div>
            </div>
        </div>

        <!-- OTHER MEMBERS -->
        {% include people-grid.html %}
    </div>

</div>

---

## Alumni

### Ph.D

[Kongpyung Moon](https://www.kpmoon.com) (2025)
<br>Assistant professor at _National University of Singapore_

[Myung Jin Kim](https://sites.google.com/view/kimmj/home) (2025)
<br>Postdoctoral Researcher at _ETRI, Korea_

[Seungwoo Je](https://www.immersivedesignresearch.com/seungwoo) (2022)
<br>Assistant Professor at _SUSTech, China_

[Joongi Shin](https://www.joongishin.com) (2021)
<br>Assistant Professor at _National Yang Ming Chiao Tung University (NYCU), Taiwan_

[Yoonji Kim](http://www.yoonji-kim.com) (2020)
<br>Assistant professor at _Chung-Ang University, Korea_

### Master

[Heeji Jolie Kim](https://joliekim.github.io) (2026, Ph.D. student at KAIST _make::lab)_, [Jee Youn Kim](https://missingscreuu.com) (2026), [Jungwoo Rhee](https://jungwoorhee.com) (2025, Ph.D. student at KAIST _make::lab_), [Zofia Marciniak](https://zosia-hci.github.io) (2025, Ph.D. student at ETH Zurich), [Jiwon Kim](https://quazycrystal.github.io) (2025, Samsung Electronics), [Jaeseong Yi](https://www.linkedin.com/in/jaeseongyi) (2024), [Haeun Lee](https://leehaeun.com) (2024), [Wooje Chang](https://scholar.google.com/citations?user=vYvAwQYAAAAJ&hl=en) (2023, Ph.D. student at University of Maryland), [Hye-Young Jo](https://www.hyeyoungjo.com) (2022, Ph.D. student at University of Colorado, Boulder), [Neung Ryu](http://www.neungryu.com) (2021, NAVER), [Daye Kang](https://www.dayekang.com) (2021, Ph.D. student at Cornell University), [Myung Jin Kim](https://sites.google.com/view/kimmj/home) (2021, Ph.D. at KAIST _make::lab_), [Hyein Lee](https://www.linkedin.com/in/hyeinlee601) (2020, NEXPACE), [Youngkyung Choi](https://www.linkedin.com/in/youngkyung-choi-choi-678982141) (2020), [Okyu Choi](https://www.linkedin.com/in/okyu59) (2019, Samsung Card), [Minkyeong Lee](https://www.linkedin.com/in/minkyeong-lee-31a551161) (2019, McKinsey & Company), [Seungwoo Je](https://www.immersivedesignresearch.com/seungwoo) (2018, Ph.D. at KAIST _make::lab_).

### Interns and Other Alumni

[Sohyeon Yu](https://autumn-temple-680.notion.site/portfolio-sohyeon-yu) (2026),[Sally Nagle](https://www.linkedin.com/in/sally-nagle-6b9a53218) (2026, New York University), [Punn Lertjaturaphat](https://punnlert.github.io) (2023-25), [Hyewon Lee](https://www.hyewon.me) (2024, Ph.D. student at Purdue University), [Lwam Z. Araya](https://lwamzeche.site/#/about) (2024, Ph.D. student at UC Davis), Yumin Jung (2024), Zhi Lin Yap (2023), [Nargiz Askarbekkyzy](https://www.linkedin.com/in/nargiz-as) (2022-23, Master at Georgia Tech), Minseo Bang (2023), Jei Kong (2022), [Nishant Nepal](https://www.linkedin.com/in/nishant-nepal-b0060911a) (2022, DEEPNOID), Yoosang Yoon (2021, Master at KAIST), [Hyunseung Lim](https://scholar.google.hk/citations?user=3h9XkqYAAAAJ&hl=en) (2020, Ph.D. student at KAIST), Edwin Truman (2019), [WooJin Lee](https://scholar.google.com/citations?user=9mgMFwIAAAAJ&hl=en) (2019, Master at CMU), Ramkrishna Prasad (2019), [Jihoon Suh](https://www.jihoonsuh.com) (2015, Master at the University of Washington), [Wooshik Kim](https://www.linkedin.com/in/wooshik-brian-kim) (2015, Master at CMU), [Hoonjin Jung](https://davidhoonjin.github.io) (Master on leave), Leila Hyelip Lee (Ph.D. alumna), Eunhee Jung (Master alumna).

### Visitors

[Sylvain Malacria](https://www.malacria.com) (2025, INRIA, France), [Shana Smith](https://asmejcise.org/editors/shana-smith-ph-d) (2025, National Taiwan University), [Anusha Withana](https://withanage.info) (2024, The University of Sydney), [Atul Chaudhary](https://www.linkedin.com/in/aayteeatul) (2025, University of Copenhagen), [Nihar Sabnis](https://scholar.google.com/citations?user=1FU5pTAAAAAJ&hl=en) (2024, Max Planck, Germany), [Chris Bannon](https://www.linkedin.com/in/cbannon/) (2024, UC Berkeley), [Takuya Takahashi](https://takuya-13068.github.io/portfolio) (2022, Tokyo Institute of Technology, Japan), [Laurenz Seidel](https://www.laurenzseidel.com) (2021, HPI, Germany), [Tram Tran](https://tramtranx.com) (2019, The University of Sydney).

### External Ph.D. or Masters committee

Professor Bianchi has been a committee member for several Ph.D. and Master dissertations:
[Madalina Nicolae](https://scholar.google.com/citations?hl=en&user=Inz6w_QAAAAJ) (Ph.D., 2026), [Diego Morra](https://scholar.google.com/citations?hl=en&user=GJynx_QAAAAJ) (Ph.D., 2025), [Ulan Kelesbekov](https://www.linkedin.com/in/ulan-kelesbekov) (Master, 2025), and [Emanuel von Zezschwitz](https://scholar.google.com/citations?user=JUw6rVgAAAAJ&hl=en) (Ph.D., 2016).

### Frequent Collaborators

Our research was possible also thanks to numerous collaborators:
[Michel Pahud](https://www.microsoft.com/en-us/research/people/mpahud/) and Mike Sinclair (Microsoft Research), [Ian Oakley](https://ee.kaist.ac.kr/en/professor/ian-oakley/) and [Sang Ho Yoon](https://sanghoy.com) (KAIST), [Daniel Ashbrook](http://danielashbrook.com) and [Valkyrie Savage](https://valkyriesavage.com) (University of Copenhagen), [Anusha Withana](https://profiles.sydney.edu.au/anusha.withana) (The University of Sydney), [Eyal Ofek](https://eyalofek.org) (University of Birmingham), [Ryo Suzuki](https://ryosuzuki.org) (University of Colorado, Boulder), [Clement Zheng](https://clementzheng.info) (National University of Singapore), [Kristina Höök](https://www.kth.se/profile/khook/) (KTH), Yi Fei Cheng and [David Lindlbauer](https://hcii.cmu.edu/people/david-lindlbauer) (Carnegie Mellon University), [Nihar Sabnis](https://scholar.google.com/citations?user=1FU5pTAAAAAJ&hl=en) (Max Planck), [Artem Dementyev](http://www.artemdementyev.com) (Google), [Pedro Lopes](http://plopes.org) (University of Chicago), [Xing-Dong Yang](https://www.sfu.ca/fas/computing/people/faculty/faculty-members/xingdong_yang.html) (Simon Fraser University), [Liwei Chan](https://scholar.google.co.uk/citations?user=yF0Cw1EAAAAJ&hl=en) (National Yang Ming Chiao Tung University), [Aaron Quigley](https://aaronquigley.org) and [Josh Andres](https://www.unsw.edu.au/staff/josh-andres) (UNSW).

Interested in collaborating with us? Please reach out.

<!-- [Jean-Charles Bazin](https://scholar.google.com/citations?user=XPZLx-8AAAAJ&hl=en) (Apple), and [Hui-Shyong](https://hsyeo.me) (Huawei), [Hamed Alavi](http://hamedalavi.com) (University of Fribourg) and [Himanshu Verma](http://vermahimanshu.com) (TU Delft), [Youngjun Cho](https://youngjuncho.com) and [Nicolai Marquardt](http://www.nicolaimarquardt.com) (UCL), [Hyeon-Jeong Suk](http://color.kaist.ac.kr) and [Tek-Jin Nam](http://cidr.kaist.ac.kr) (KAIST Design), [Geehyuk Lee](http://hcil.kaist.ac.kr/?page_id=349) (KAIST School of Computing), [Hyoungshick Kim](https://seclab.skku.edu) (SKKU). -->

<!-- IMAGE  -->
<!-- <div class="img-container">
    <img src="/images/people/group.jpg" alt="The Lab" style="width:100%;">
    <h5 class="text-overlay">Few hours before the CHI deadline...</h5>
</div> -->

<!-- <a href="contact.html" class="button button--large" style="margin-top:1.5rem; display:inline-block;">Contact us</a> -->
