# Raqeeb AI: A Real-Time Intelligent Employee Monitoring System

**Status:** in development. The prototype is not built yet.

Raqeeb AI is a student-led project at Assiut University, Egypt. It is a real-time system that detects the employees in a camera view, tracks each of them with a stable ID, estimates their body pose, recognises the actions they perform, identifies them by face, and produces an end-of-day report of everything detected for every employee.

The first deployment is the university print shop, which employs 68 people and where smoking near paper and machinery is a real fire risk.

## The problem

The print shop employs 64 people: office and administrative staff, and technicians working around paper and machinery. The manager, who also oversees the cameras, identified smoking near paper and machinery, including machines that use flammable materials, as the main fire risk. Human supervision cannot watch every area continuously, and there is no record of what actually happened during the day.

## What the system does

1. Detect the employees present in the camera view.
2. Track each employee across frames and keep a stable ID for each one.
3. Estimate body pose and movement.
4. Recognise the action being performed, such as smoking.
5. Identify the employee by face.
6. Process all of the above in real time as the camera runs.
7. Produce an end-of-day report with the events detected for each employee.

## When an event counts

Lighting a cigarette is a fast action. The flame is small, and the first frame or two can be blurred, so a single frame is not reliable enough to act on.

The system does not record an event from one frame. It waits until the lit cigarette is confirmed across a short run of consecutive frames, then records the timestamp of the first frame in that run as the event time. The reported time stays the moment of lighting, while the detection itself is stable enough not to fire on noise.

The same confirmation rule applies to the other events the system logs.

## What the system produces

The output is one report at the end of the day, listing the events detected for each employee. The system sends no real-time alerts. Real-time here means the video is processed live and events are logged as they happen; the record is read at the end of the day, not pushed to anyone while it happens.

## Pipeline

Detection → tracking → pose estimation → action recognition → confirmation over consecutive frames → face identification at the moment of the event → event log → end-of-day report.

Model selection is still in progress, so this README does not name models yet.

## Responsible technology by design

- The workers have given their consent, and they know the system exists, what it records, and why.
- Face recognition runs only when an event is detected. It is not running continuously on everyone in frame.
- Images are stored for incidents only, kept for a limited period, then deleted.
- The manager is the only person responsible for the system and the only one who receives the reports.
- Its purpose is safety in a workplace with a documented fire risk, and the reports serve that purpose.
- The output is a record of events to act on, not a performance score for individuals.

## Current stage

Early. The team is selecting detection models and building the first prototype. The print shop manager welcomes the idea.

## Roadmap

**Done:** problem definition, requirements, responsible-use policy, worker consent.

**In progress:** model selection, first prototype.

**Next:** live camera test, pilot in the print shop with the manager's feedback, and measuring whether smoking near paper and unauthorised absence decrease.

## Future

If the print shop pilot works, the same approach and the same safeguards can extend to other university workshops, factories and warehouses in Egypt.
