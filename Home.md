# Video Automation

Virtual Y Video Automation (`VYVA`) is a tool to simplify converting your Virtual Y Live Stream recordings into Virtual Y On-demand videos.

`VYVA` consists of 2 components - a Drupal module and a standalone application (conversion tool).

The Drupal module takes care of providing a user-friendly for:
- looking up live stream recording (binding Vimeo videos with Live stream instances)
- configuring conversion (trimming videos, setting pre-/post-rolls, selecting thumbnails)
- generating thumbnails
- displaying conversion progress
- generating Virtual Y Video nodes
- sending email notifications about status changes

The conversion tool does the heavy lifting on:
- organizing conversion queue
- downloading and uploading video files from/to Vimeo
- trimming and combining videos 
- adjusting sound
- saving thumbnails as images
- notifying Drupal website upon conversion completion

2 components interact via a secure connection (over HTTPs).

The conversion tool is based on Linux, Nginx, Jenkins, Puppeteer and uses Let's Encrypt to set up SSL certificates.




## Limitations

Presently, it only works with Vimeo.