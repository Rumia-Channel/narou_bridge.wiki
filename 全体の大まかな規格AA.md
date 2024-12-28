  
 {    
    "get_date": "データを取得した日時 ISO 8601 JST(UTC+9)形式",  
    "title": "小説のタイトル",  
    "id": "小説の任意のID(サイトごとに被らなければ良い)",  
    "url": "小説の公開されているURL",  
    "author": "著者名",  
    "author_id": "著者のID(サイトごとに被らなければ良い)",  
    "author_url": "著者のページのURL",  
    "caption": "小説の概要",  
    "total_episodes": 実際に閲覧できるエピソード数(非公開を含まない) 数値,  
    "all_episodes": システムで感知できたエピソード数(非公開も含む) 数値,  
    "total_characters": 実際に閲覧できる文字数(非公開を含まない) 数値,  
    "all_characters": システムで感知できた文字数(非公開も含む) 数値,  
    "type": "短編|連載中|完結済 のいずれか",  
    "createDate": "小説の作成日時 ISO 8601 JST(UTC+9)形式",  
    "updateDate": "小説の改稿日時 ISO 8601 JST(UTC+9)形式",  
    "episodes": {  
        "n": {  
            "id": "第n話のID",  
            "chapter": "第n話のチャプター" (チャプター分けされない場合は null),  
            "title": "第n話のタイトル",  
            "textCount": 第n話の文字数 数値,  
            "introduction": "第n話の前書き",  
            "text": "第n話の本文",  
            "postscript": "第n話のあとがき",  
            "createDate": "第n話の作成日時 ISO 8601 JST(UTC+9)形式",  
            "updateDate": "第n話の改稿日時 ISO 8601 JST(UTC+9)形式"  
        }  
    }  
 }
