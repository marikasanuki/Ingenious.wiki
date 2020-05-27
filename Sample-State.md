```
{

    entities: {
        users: {
            1: {
                id: 1,
                username: "iLovemusic", 
                authoredAnnotationIds: [1, 2],
                authoredCommentIds: [8, 9, 10],
                authoredUpVoteIds: [4, 5],

            },
            2: {
                id: 2,
                username: "lyricist787", 
                authoredAnnotationIds: [11, 32, 45],
                authoredCommentIds: [2, 24, 26],
                authoredUpVoteIds: [2, 3, 18],

            }
        },
        tracks: {
            1: {
                id: 1, 
                title: "Programs",
                artist: "Mac Miller", 
                album: "Programs",
                lyrics: "Yep, yep, yep, yuh, yep, yep
                        I don't got a reason to lie, they gave me the key to the sky
                        But I'd rather open my eyes, 'cause that's what'll keep me alive
                        Somethin' that's easin' my mind, please do not fuck up my day
                        Everybody want a headline, I don't got nothin' to say
                        'Cept I'm comin' back with the freshness
                        You know I love makin' an entrance
                        Now now, don't get defensive, time is a matter of seconds
                        (One, two, yeah)
                        Off to see the wizard, lead the picture
                        Me and liquor, evil mixture, demons clitter
                        Clean the whiskers, seeking Mr. Fisherman
                        Back on my shit again, doin' my own dance
                        Feel the rhythm that's no hands, I tell ya vision like programs
            }, 
            2: {
                id: 2, 
                title: "Algorithm",
                artist: "Muse", 
                album: "Simulation Theory",
                lyrics: "Burn like a slave
                        Churn like a cog
                        We are caged in simulations
                        Algorithms evolve
                        Push us aside and render us obsolete
                        This means war
                        With your creator
                        This means war
                        With your creator
                        Reload, crash out",
                },
            3: {
                id: 3, 
                title: "Turning Tables",
                artist: "Adele", 
                album: "21",
                lyrics: "Close enough to start a war
                        All that I have is on the floor
                        God only knows what we're fighting for
                        All that I say, you always say more
                        I can't keep up with your turning tables
                        Under your thumb, I can't breathe
                        So, I won't let you close enough to hurt me
                        No, I won't rescue you to just desert me
                        I can't give you the heart you think you gave me
                        It's time to say goodbye to turning tables
                        To turning tables",
                },
        }, 
        annotations {
            1: {
                id: 1, 
                annotation: "In a 2006 interview, Mac Miller said one of his hobbies outside of music was programming.",
                authorID: [3],
                trackID: [2],
            }
            2: {
                id: 2, 
                annotation: "Adele describes a relationship that has turned sour, where she feels stifled and ready to leave.",
                authorID: [14],
                trackID: [3],
            }
        },
        upvotes {
            1: {
                id: 1, 
                upvoteValue: 1,
                authorId: 14,
                annotationId: 1, 
                upvotableId: 3,
                upvotableType: 5,

            }
            2: {
                id: 2, 
                upvoteValue: 1,
                authorId: 5,
                annotationId: 12, 
                upvotableId: 6,
                upvotableType: 7,

            }
        },
        comments {
            1: {
                id: 1, 
                comment: "This is my new all-time favorite song.", 
                authorId: 8,
                trackId: 1,
            }
            2: {
                id: 2, 
                comment: "This track reminds of another song but I can't think of it right now.", 
                authorId: 8,
                trackId: 1,
            }
        }
    }, 
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Your username or password is incorrect"],
        annotateForm: ["Annotation cannot be blank."], 
        commentForm: ["Comment cannot be blank."]
    }, 
    session: { currentUserId: 3 }

}
```