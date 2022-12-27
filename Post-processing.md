Post-processing in Tsundoku's case is the act of re-encoding downloaded releases for lower file sizes. Ffmpeg is required.

If you installed Tsundoku via Docker, ffmpeg will already be available and ready to use. Otherwise, the ffmpeg executable will need to be accessible via shell command `ffmpeg`. If Tsundoku cannot access ffmpeg, post-processing will be disabled and it will inform you that ffmpeg cannot be found.

Files will be re-encoded with H.264. You can disable post-processing for specific shows be clicking the magic wand button in the top right when editing or adding new shows.

With post-processing, you are also able to set an encoding time. This is the time range in which new encode tasks are able to be started. Note that if an encode task is started during this time frame it will not stop or pause when the time frame ends.