### Welcome to the FitVision wiki!

## Introduction
FitVision is an application for automatic exercise technique analysis using computer vision and machine learning. The system processes exercise videos, tracks body movement, divides sets into individual repetitions, detects predefined technique errors, and provides actionable feedback.

## Relevance
Most existing fitness applications focus primarily on workout planning, repetition counting, weight tracking, and general progress monitoring rather than analyzing how exercises are actually performed. At the same time, hiring a personal trainer can be expensive, and relying on general video guides often fails to account for individual body traits, increasing the risk of injury and reducing training effectiveness. We propose an accessible tool that allows users to analyze their exercise technique using ordinary cameras without needing wearable sensors or specialized equipment.

## Goal
Our goal is to develop a working prototype of FitVision that can automatically analyze exercise technique from video and provide structured feedback about predefined errors. The project will demonstrate the complete processing pipeline, support two multi-view recording modes (using two separate cameras simultaneously, or recording two sequential sets from different angles within the application), and focus on researching reliable methods for movement data processing, repetition detection, feature extraction, and machine learning analysis.

## Potential Risks and Mitigation
Pose Estimation Accuracy
Risk: Poor lighting or loose clothing can prevent the ML model from performing a correct and accurate analysis.
Mitigation: The application will provide recommendations for camera placement and positioning the person within the frame.

## Multi-Camera Synchronization
Risk: During simultaneous recording, different cameras may have different frame rates, delays, or recording start times.
Mitigation: The initial implementation can use approximate synchronization based on timestamps or recording start time.

## Computational Load
Risk: Video processing and result generation can require significant computational resources and increase battery consumption when performed directly on a mobile device.
Mitigation: The main processing pipeline will run on the server side, while the mobile application will handle recording, video uploading, and displaying the analysis results.