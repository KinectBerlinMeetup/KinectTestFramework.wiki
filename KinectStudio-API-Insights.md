This will contain an unsorted bunch of insights that we gathered about the KinectStudio API. (Tala, 24.04.15)

# Knowledge
* KStudioPlayback can be started as paused
* KStudioPlayback.Mode can be set as KStudioPlaybackMode.TimingDisabled to change the timing of the events. Events are provided as fast as possible and seems to depend on disposing time of the frames. (aprox. 3x faster)

# Assumptions
* Mit Playback.SeekByRelativeTime kann man an eine bestimmte Stelle im Stream Springen?
* Mit Playback.StepOnce bekommt man genau das nächste Event?
* Man scheint nicht mehrere Clients initialisieren zu können? 
* Client.CreateRerecording kann File neu Aufnehmen und dadurch kürzen?