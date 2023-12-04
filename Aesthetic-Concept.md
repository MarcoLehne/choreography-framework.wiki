# Aesthetic Concept of Sequences

## Understanding Sequences
A "sequence" is a coherent, cohesive unit of camera motions, akin to a sentence in natural language. It's a meaningful whole made of "segments", each representing a distinct phase or style of camera movement.

## Segmentation and Segments
"Segmentation" refers to how a sequence is subdivided into segments. Each "segment" is a smaller, coherent unit within the sequence and is itself made up of "camera motions".

### Segment Characteristics
- **Segments as Words**: If a sequence is a sentence, then each segment is a word within that sentence. The order and relationship between these segments are vital.
- **Naming Segments**: Segments are given expressive, human-readable names that reflect their character or movement style.

## Camera Motions
The "camera_motion" is the fundamental unit of a segment. It's a static description at a moment in time, defining a trajectory along six axes (x, y, z, 3d_x, 3d_y, 3d_z) to create the illusion of motion.

## Lifecycle of Camera Motion
Each camera motion has a lifecycle, comprising its "duration", "anchor", and "graph". These aspects dictate how the motion transitions, peaks, and fades.

### Components of Lifecycle
- **Duration**: The span of the camera motion, divided into onset, peak, and offset durations.
- **Anchor**: The starting and ending points of the motion's trajectory.
- **Graph**: The interpolation method (currently only "exponential") for the onset and offset phases.

## Analogies to Understand Sequences
- **Natural Language Analogy**: A sequence is like a sentence; a segment is a word, and a camera motion is a syllable.
- **Musical Analogy**: In music terms, a sequence is a melody, segments are phrases, and camera motions are individual notes with glissando transitions.
- **Book Analogy**: A sequence is a book where camera motions are like page flips, and the actual contents of the pages are beyond SB's concern.

## Example Sequence Structure
```json
{
    "name": "Ethereal Glide verse 1 2/2",
    "total_amount_camera_motions": "8",
    "values": [
        {
            "name": "Mystic Float",
            "amount_camera_motions": "2",
            "camera_motions": [
                {
                    "axis": {
                        "3d_z": -0.6,
                        "x": 0.4
                    },
                    "duration": {
                        "onset_duration": 0.1,
                        "peak_duration": 0.8,
                        "offset_duration": 0.1
                    },
                    "anchor": {
                        "onset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        },
                        "offset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        }
                    },
                    "graph": {
                        "onset_graph": "exponential",
                        "offset_graph": "exponential"
                    }
                },
                {
                    "axis": {
                        "3d_y": 0.5,
                        "z": 0.4
                    },
                    "duration": {
                        "onset_duration": 0.1,
                        "peak_duration": 0.8,
                        "offset_duration": 0.1
                    },
                    "anchor": {
                        "onset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        },
                        "offset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        }
                    },
                    "graph": {
                        "onset_graph": "exponential",
                        "offset_graph": "exponential"
                    }
                }
            ]
        },
        {
            "name": "Celestial Sway",
            "amount_camera_motions": "2",
            "camera_motions": [
                {
                    "axis": {
                        "3d_y": 0.5,
                        "z": -0.3
                    },
                    "duration": {
                        "onset_duration": 0.15,
                        "peak_duration": 0.7,
                        "offset_duration": 0.15
                    },
                    "anchor": {
                        "onset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        },
                        "offset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        }
                    },
                    "graph": {
                        "onset_graph": "exponential",
                        "offset_graph": "exponential"
                    }
                },
                {
                    "axis": {
                        "3d_x": -0.6,
                        "y": -0.4
                    },
                    "duration": {
                        "onset_duration": 0.15,
                        "peak_duration": 0.7,
                        "offset_duration": 0.15
                    },
                    "anchor": {
                        "onset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        },
                        "offset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        }
                    },
                    "graph": {
                        "onset_graph": "exponential",
                        "offset_graph": "exponential"
                    }
                }
            ]
        },
        {
            "name": "Harmonic Dive",
            "amount_camera_motions": "2",
            "camera_motions": [
                {
                    "axis": {
                        "x": 0.6,
                        "z": -0.5
                    },
                    "duration": {
                        "onset_duration": 0.2,
                        "peak_duration": 0.6,
                        "offset_duration": 0.2
                    },
                    "anchor": {
                        "onset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        },
                        "offset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        }
                    },
                    "graph": {
                        "onset_graph": "exponential",
                        "offset_graph": "exponential"
                    }
                },
                {
                    "axis": {
                        "3d_z": 0.5,
                        "y": 0.4
                    },
                    "duration": {
                        "onset_duration": 0.2,
                        "peak_duration": 0.6,
                        "offset_duration": 0.2
                    },
                    "anchor": {
                        "onset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        },
                        "offset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        }
                    },
                    "graph": {
                        "onset_graph": "exponential",
                        "offset_graph": "exponential"
                    }
                }
            ]
        },
        {
            "name": "Serenity Drift",
            "amount_camera_motions": "2",
            "camera_motions": [
                {
                    "axis": {
                        "3d_x": -0.4,
                        "z": 0.5
                    },
                    "duration": {
                        "onset_duration": 0.3,
                        "peak_duration": 0.4,
                        "offset_duration": 0.3
                    },
                    "anchor": {
                        "onset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        },
                        "offset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        }
                    },
                    "graph": {
                        "onset_graph": "exponential",
                        "offset_graph": "exponential"
                    }
                },
                {
                    "axis": {
                        "x": 0.4,
                        "3d_y": 0.6
                    },
                    "duration": {
                        "onset_duration": 0.3,
                        "peak_duration": 0.4,
                        "offset_duration": 0.3
                    },
                    "anchor": {
                        "onset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        },
                        "offset_anchor": {
                            "2D": 0.2,
                            "3D": 0.2,
                            "meaning": "absolute"
                        }
                    },
                    "graph": {
                        "onset_graph": "exponential",
                        "offset_graph": "exponential"
                    }
                }
            ]
        }
    ]
}
