---
# Leave the homepage title empty to use the site title
title:
date: 2022-10-24
type: landing

sections:
  - block: markdown
    id: landing-header
    content:
      title: |
        Welcome to the <br> Computational 3D Imaging and Measurement (3DIM) Lab!
      subtitle: |
        <h4>At the <a href="https://www.optics.arizona.edu" class="optics-label-hero">Wyant College of Optical Sciences</a> - University of Arizona</h4>
      text: |
        {{< figure src="website_slider_photos/00.png" library="true" class="project-section-wrap-image" width="700px" max_width="50%" caption="The 3DIM Lab in October 2026. [Click here](/people) to see the current roster of lab members." >}}

        At the 3DIM Lab, we study how light carries information about an object’s shape, motion, or internal structure and how much of that information can be recovered by computational optical sensors. Our research combines principles from physical optics, signal processing, computer vision, and information theory. We bring these disciplines together to address real-world challenges in computational optics, computational imaging, holography, optical metrology, and biomedical optics, with the goal of "making the unseen visible."

        #### Our Projects:
    
        The techniques we develop and systems we build have applications in fields such as medicine, industrial inspection, robotics, automotive sensing, virtual reality, optical communications, or cultural heritage preservation. Current projects include techniques and systems to [image through scattering media such as tissue and fog](https://3dim.optics.arizona.edu/projects/swi/) and [multimodal 3D metrology approaches for challenging mixed-reflectance surfaces in industrial inspection](https://3dim.optics.arizona.edu/projects/industrialinspection/) and [medical imaging](https://3dim.optics.arizona.edu/projects/medical3dimaging/). Moreover, we work on [methods for precise VR eye tracking](https://3dim.optics.arizona.edu/projects/eyetracking/), [computational spectroscopy techniques for semiconductor thin-film characterization](https://3dim.optics.arizona.edu/projects/thinfilm/), and [techniques for wavefront control in holographic light engines and free-space optical communications](https://3dim.optics.arizona.edu/projects/ao/).
  - block: hero
    id: landing-bio
    content:
      image:
        filename: fwillomitzer_avatar.jpg
      text: |
        **Lab Director:**
        
        Florian Willomitzer
        
        Associate Professor of Optical Sciences<br>
        
        [see bio and short CV here >>](/author/florian-willomitzer)
        
  - block: collection
    id: news
    content:
      title: News
      subtitle: 'See our [news archive>>](/news)'
      text:
      count: 8
      filters:
        author: ''
        category: ''
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
      page_type: news
    design:
      view: community/news
      columns: '2'
  
  - block: portfolio
    id: research
    content:
      title: Research
      subtitle:
      text:
      #count: 0
      filters:
        # Folders to display content from
        folders:
          - projects
        # Only show content with these tags
        tags: []
        # Exclude content with these tags
        exclude_tags: ["hide-project"]
        # Which Hugo page kinds to show (https://gohugo.io/templates/section-templates/#page-kinds)
        kinds:
          - section
      # Field to sort by, such as Date or Title
      sort_by: weight
      sort_ascending: false
      #offset: 0
      #order: desc
      #page_type: projects
    design:
      view: 3
      columns: '1'
      spacing:
        padding: ['20px', '0', '20px', '0']

  - block: collection
    id: selected-publications
    content:
      title: Selected Publications
      subtitle: 'See [all publications by year>>](/publication)'
      text:
      count: 14
      filters:
        author: ''
        category: ''
        featured_only: true
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
      page_type: publication
      sort_by: landing_weight
    design:
      view: citation
      columns: '2'

  - block: collection
    id: talks
    content:
      title: Talks
      subtitle: 'See our [talk archive>>](/talks) for more recordings. See list of [Invited Talks and Keynotes>>](/author/florian-willomitzer/#invited-talks-and-keynotes) for links to most recent talks and recordings.'
      text:
      count: 4
      filters:
        author: ''
        category: ''
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
      sort_by: landing_weight
      page_type: talks
    design:
      view: community/talk
      columns: '2'

  - block: collection
    id: mediacoverage
    content:
      title: Media Coverage
      subtitle: '[Click here](/media) to view more news stories'
      text: 
      count: 3
      offset: 0
      order: desc
      page_type: media
      sort_by: media_weight
    design:
      view: community/compact_dateless
      columns: '2'

  - block: markdown
    id: joinus
    content:
      title: Join Us
      subtitle:
      text: |
        We are always looking for motivated people interested in pursuing a research project or thesis in our lab. Prospective Students or Postdocs should have a background in Optics, Computer Science, Image and Signal Processing, or similar disciplines.
        
        Please contact [Prof. Willomitzer](mailto:fwillomitzer@arizona.edu) if you are interested.
    design:
      columns: '2'

  - block: markdown
    id: sponsoredresearch
    content:
      title: Sponsored Research
      subtitle: 'Past and Present'
      text: |
        The work shown on this website has been generously funded by the agencies and industry partners listed below. Prof. Willomitzer was directly awarded funding as Principal Investigator (PI) or Co-Principal Investigator (Co-PI) from NSF, NIH, AFOSR, NCMS, NEH, OPTICA, Meta, Texas Instruments, Amazon, and MAGNA.
        {{<figure library="true" src="Sponsored_all.jpg" width="800">}}  
    design:
      columns: '2'
      spacing:
        padding: ['20px', '0', '20px', '0']

  - block: markdown
    id: collaborations
    content:
      title: Collaborations
      subtitle: 'Past and Present'
      text: |
        {{<figure library="true" src="Collaborations_all.jpg" width="800">}}  
    design:
      columns: '2'
      spacing:
        padding: ['20px', '0', '20px', '0']
  
  - block: markdown
    id: contact
    content:
      title: Contact
      subtitle:
      text: |
        Florian Willomitzer

        fwillomitzer \[at\] arizona \[dot\] edu

        Wyant College of Optical Sciences - University of Arizona
        Computational 3D Imaging and Measurement (3DIM) Lab
        Meinel Building, Room 629
        1630 E University Blvd, Tucson, AZ 85721

    design:
      columns: '2'
      spacing:
        padding: ['20px', '0', '20px', '0']
  
  - block: markdown
    content:
      title:
      subtitle:
      text: |
        {{% cta cta_link="./people/" cta_text="Meet the team →" %}}
    design:
      columns: '1'
---
